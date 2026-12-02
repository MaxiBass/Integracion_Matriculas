# Decisiones — Matrículas

Registro de por qué la integración es como es. Antes de "mejorar" algo que
parezca raro, busca aquí si ya se decidió.

Este repositorio es **público**: aquí no aparecen matrículas ni nombres
reales. Las comprobaciones con datos reales se hicieron fuera del repo.

## 1. Qué sustituye

El sistema anterior, en el HA de casa, eran unas 25 piezas repartidas en 7
sitios:

- `packages/videoportero/`: `plates.json`, `save_plate.py`,
  `update_plate.py`, `delete_plate.py`, 4 `shell_command` que los lanzan y el
  `command_line` `sensor.plates_content` que hace `cat` del JSON cada 30 s.
- `packages/videoportero/helpers.yaml`: `input_text.matricula_pendiente`,
  `nombre_propietario`, `editar_matricula`, `editar_nombre`,
  `input_boolean.editar_notify`, `nueva_matricula_notify`.
- `scripts.yaml`: `guardar_matricula_nueva`, `actualizar_matricula`,
  `eliminar_matricula`, `cargar_matricula_editar`, `cancelar_edicion`,
  `limpiar_nueva_matricula`.
- `custom_templates/matriculas.jinja`: la macro `buscar_matricula`.
- Automatizaciones: "VTO - Visita unificada" (la parte de matrícula),
  "VTO - Guardar nombre desde notificación" y "VTO - Ignorar matrícula desde
  notificación".
- Dashboard `gestion_de_matriculas`.

Fallos que tenía y que esta integración corrige:

- **Pérdida total de datos.** `save_plate.py` y `update_plate.py` capturaban
  cualquier error al leer el JSON con un `except:` y seguían con un registro
  vacío, así que un fichero ilegible acababa sobrescrito con una sola
  matrícula. Además la escritura no era atómica.
- **Renombrar duplicaba.** Cambiar la matrícula en el formulario de edición
  creaba la nueva y dejaba la antigua.
- **Errores invisibles.** Un `shell_command` que falla no detiene el script;
  el formulario se vaciaba igual y parecía guardado.
- **Paso 3b de la macro muerto** (ver §3).
- **"Ignorar" no recordaba nada**: la misma desconocida volvía a preguntar.

## 2. Integración y no add-on

Un add-on es un contenedor aparte. Solo compensaría si hiciera el OCR, y eso
ya lo hace Frigate 0.18 (unos 55 ms por lectura en este equipo). Todo lo
demás —guardar datos, servicios, eventos, MQTT, entidades, un panel— lo da HA
por dentro, sin otro proceso que mantener ni una API por medio.

## 3. La tolerancia a errores es un porte fiel de la macro

`coincidencia.py` reproduce `buscar_matricula` paso a paso, incluida la
normalización posicional y el diccionario de confusiones, para que el cambio
de sistema no cambie qué coche se reconoce.

Verificado el 24/09/2026: la macro (ejecutada con el motor de plantillas de
HA 2026.9.2) y el porte dan **el mismo resultado en 949 casos**: las 50
lecturas distintas que Frigate había guardado en dos meses, más todas las
variantes de un carácter de 12 matrículas registradas y casos límite.

Con una diferencia a propósito: **el paso 3b funciona**. En la macro, la
lista de candidatos de "un carácter distinto cualquiera" se reasignaba dentro
de un `for` sin `namespace`; en Jinja esa asignación no sobrevive al bucle,
así que el paso nunca encontraba nada. En dos meses dejó sin reconocer dos
coches registrados, que abrieron una visita completa como desconocidos. La
macro de producción se corrigió el mismo día, y la comparación de arriba se
hizo contra la versión corregida.

Detalles que parecen mejorables y no se tocan:

- Con **más de un candidato** no se elige ninguno, y si 3a es ambiguo no se
  prueba 3b. Una lectura ambigua no es fiable.
- La normalización posicional (paso 1) no hace nada con la configuración
  actual de Frigate: su `format` (`^[0-9]{4}[BCDFGHJKLMNPRSTVWXYZ]{3}$`)
  descarta cualquier lectura con letras en la parte numérica o cifras en la
  de letras. Se mantiene por fidelidad y por si ese `format` cambia.

**Divergencias conscientes desde la v0.3.3** (revisión del 08/11/2026). La
macro ya no existe en casa (`custom_templates/matriculas.jinja` no se
encuentra al renderizarla, comprobado el 08/11), así que no hay que tocarla
ni volver a comparar: `coincidencia.py` es la referencia.

- **Lectura tal cual y corregida.** La corrección posicional del paso 1
  supone el formato actual (NNNNLLL) y se aplicaba a cualquier lectura de 7
  caracteres. Con una provincial antigua (letra, 4 cifras y 2 letras) daba
  falsos negativos: `B1234XY` leída `B1234XV` pasaba a `81234XV`, a dos
  caracteres de la guardada, y no se reconocía. Ahora los pasos 3a y 3b
  comparan la lectura tal cual y la corregida y se quedan con la menor
  diferencia. Se prefirió a «corregir solo si el resultado tiene formato
  español actual» porque esa regla pierde lecturas del formato actual con
  un error en otra posición (`I234BCF` → `1234BCD`). El paso 2 (exacta tras
  corregir) no cambia.
- **Longitud mínima 6 para las aproximadas.** `LONGITUD_MINIMA` del registro
  es 2, y el paso 3b aceptaba un carácter distinto en matrículas de 2 a 4
  caracteres: casi cualquier lectura corta coincidía con una registrada, y
  una aproximada abre (§4). Ahora 3a y 3b solo se aplican a lecturas de 6
  caracteres o más (las provinciales más cortas, como `M1234X`, tienen 6);
  las más cortas tienen que ser exactas.

## 4. Una coincidencia aproximada SÍ abre la puerta

Decisión expresa de Maxi (24/09/2026). `abrir` del evento es el de la
matrícula registrada, se haya reconocido exacta o aproximada. No es un
descuido: no "arreglarlo".

Lo que sí no abre nunca: desconocidas, ignoradas y caducadas.

Las matrículas importadas del sistema anterior entran con `abrir: true`,
porque allí cualquier conocida con aviso abría cuando la apertura automática
estaba activa. Las nuevas también, por la misma razón. El control global
sigue siendo `input_boolean.apertura_automatica_al_timbrar`.

## 5. Almacenamiento en dos ficheros

- `.storage/matriculas.registro`: matrículas e ignoradas. Solo se escribe
  cuando alguien edita, siempre con `atomic_writes`.
- `.storage/matriculas.detecciones`: estadísticas e historial (500
  entradas). Cambia a menudo, así que se escribe con 60 s de retardo, y se
  vuelca al descargar la integración.

Separados para que las escrituras frecuentes nunca puedan tocar el registro.
Si HA encuentra uno corrupto, lo aparta como `.corrupt.<fecha>` y abre un
aviso en Reparaciones: no se pierde nada en silencio. Si el que falta es el
registro y existe el `plates.json` antiguo, se reimporta.

La importación automática solo ocurre cuando el registro no existe. Si falla
(fichero ilegible), no se guarda nada y se vuelve a intentar en el siguiente
arranque.

## 6. Segfault al cerrar el intérprete en las pruebas (no es de esta integración)

Con HA 2026.9.2 y el Python 3.14.7 de python.org en macOS, el proceso de
pruebas termina con un segfault (código 139) al cerrar el intérprete, cuando
la recogida de basura descarga los módulos. Ocurre después de que todas las
pruebas hayan terminado.

**Pasa con cualquier entrada de configuración cargada**: con esta integración,
con una integración de juguete cuyo `async_setup_entry` solo devuelve `True`,
y con la integración oficial `sun`. Sin ninguna entrada, sale limpio. El
informe de macOS muestra el acceso a `0xdddddddddddddddd`, el patrón con el
que el depurador de memoria de CPython rellena la memoria ya liberada: es un
uso de memoria liberada en código nativo, algo que Python puro no puede
provocar. Es un fallo de HA o de CPython en este entorno, no de esta
integración.

`tests/test_matriculas.py` termina con `os._exit()` para que el código de
salida refleje las pruebas y no ese fallo.

Una primera investigación culpó al detector de esta integración. Estaba mal
por dos trampas del arnés, que conviene no repetir:

- Sustituir en caliente el logger o un método por objetos definidos en el
  script cambia el orden en que se libera la memoria al cerrar, y eso basta
  para que el fallo aparezca o desaparezca. No sirve para aislar.
- `tests/test_matriculas.py` mete la raíz del repo al principio de
  `sys.path`. Un script que lo importe carga siempre `custom_components` del
  repo, no el del directorio de configuración temporal, así que las copias
  editadas no llegan a ejecutarse.

## 7. Cada coche, un evento y una estadística

Frigate publica varias lecturas del mismo coche (mismo `id`) con
puntuaciones crecientes. El detector lanza `matriculas_detectada` la primera
vez y solo repite si la identificación mejora: de desconocida o ignorada a
caducada o conocida, o del mismo rango con más puntuación. Una lectura peor
no se anuncia.

Tras 30 s sin lecturas nuevas el coche se cierra y se anota **una vez** en
las estadísticas, con la mejor identificación. Así las lecturas malas previas
no inflan la lista de desconocidas.

## 8. `entity_id` fijos

`sensor.matriculas_registradas` y `event.matriculas_deteccion` se fijan en
el código. En HA 2026.9 el `entity_id` se genera a partir del nombre en
inglés salvo en algunos idiomas, y las automatizaciones necesitan un nombre
estable.

## 9. El panel

- **Un solo fichero JS, sin dependencias ni compilación.** Un custom element
  con Shadow DOM y las variables CSS del tema de HA. Nada de Lit desde un CDN:
  el panel tiene que funcionar aunque la casa se quede sin Internet.
- **Lee por websocket, escribe por servicios.** `matriculas/suscribir` manda
  todos los datos y los reenvía en cuanto cambia algo (edición o detección
  cerrada). Las ediciones llaman a los servicios de siempre, así que la
  validación y los errores son los mismos que desde una automatización.
- **Para todos los usuarios** (`require_admin: false`): no solo los
  administradores ponen nombres a las matrículas nuevas.
- **Pulsar fuera del diálogo no lo cierra.** En el móvil es fácil tocar fuera
  sin querer y se perdía lo escrito. Se cierra con la X, Cancelar o Escape.
- **Añadir una que ya existe da error** en vez de sobrescribirla (el servicio
  `guardar` sí sobrescribe: lo usan las notificaciones).
- **Borrar pide una segunda pulsación**, sin diálogo de confirmación aparte.
- **Solo en español.** Es una integración personal; los textos del panel no
  pasan por las traducciones de HA. Los mensajes de error del backend sí
  tienen su versión en español dentro del panel, porque el mensaje que HA
  genera a partir de la clave de traducción sale en inglés.
- **Fotos del proxy de notificaciones de Frigate**, que no necesita el token
  de HA (una `<img>` no lo manda). Si Frigate ya no conserva la foto, se
  quita el hueco.
- **Historial: las últimas 100** en el panel, de las 500 guardadas.
- **Lo más reciente arriba en todas las pestañas** (decisión de Maxi, v0.3.1).
  Registradas parte de «Última visita» (las nunca vistas, al final y por
  nombre) y conserva el selector. Desconocidas va por la última vez vista,
  aunque otra se haya visto más; Historial, por la hora de la detección, no
  por el orden en que se cerró cada coche; Ignoradas, por la fecha en que se
  ignoró. Se ordena en el panel, no en `instantanea()`, para no cambiar lo
  que devuelve `matriculas.listar` (desconocidas de más a menos vistas).

- **Icono propio** en `custom_components/matriculas/brand/` (`icon.png`
  256×256 e `icon@2x.png` 512×512), v0.3.2. Desde HA 2026.9 el componente
  `brands` sirve las imágenes de una integración custom desde esa carpeta, y
  solo la busca al arrancar: hace falta reiniciar tras instalarlo. Es un
  diseño propio (una matrícula europea con texto inventado dentro de las
  esquinas de un visor), dibujado con `docs/icono/generar.py` (Pillow, que ya
  trae HA). Sirve igual en tema oscuro: sin `dark_icon.png`, HA usa este.
- **Filtro «Nunca vistas» / «Sin ver en 60 días»** en Registradas (v0.3.4):
  el 03/12/2026, 26 de las 45 registradas no se habían leído ni una vez en
  diez semanas. Solo enseña; borrar o caducar lo decide la persona. El sensor
  lleva además el atributo `desconocidas`, para avisos o paneles.

Probado con `tests/panel_demo.html` en escritorio y móvil (375 px), en tema
claro y oscuro. Dos fallos encontrados así: la foto grande del diálogo se
montaba sobre el campo de la matrícula (`aspect-ratio` dentro de una rejilla),
y un nombre largo desbordaba la página en el móvil (hacía falta
`minmax(0, 1fr)` en la columna de la lista).

Un tercero solo se vio en el HA real, porque la demostración simula una
pantalla estrecha: el botón del menú salía siempre, también con la barra
lateral abierta. `.icono { display: inline-flex }` ganaba al atributo
`hidden`. Ahora hay una regla `[hidden]` que manda, y el botón sigue la misma
lógica que el `ha-menu-button` de HA: se ve en pantalla estrecha o con la
barra lateral siempre oculta (v0.2.1).

## 10. Matrículas mal guardadas (v0.3.0)

Problema: si la primera lectura de un coche era errónea y se guarda así, la
tolerancia a errores lo sigue reconociendo, pero la matrícula queda mal para
siempre.

Estudio con los dos meses de lecturas que guardaba Frigate (357 visitas,
27/07–24/09/2026), antes de decidir nada:

- Frigate leyó mal una matrícula registrada en el **1 %** de las visitas (3 de
  315).
- **Los errores no se repiten**: la matrícula más vista (133 visitas) se leyó
  mal una vez; otra, dos veces, cada una con un error distinto. Nunca el mismo
  error dos veces.
- Había un caso real: la misma persona registrada dos veces, con dos
  matrículas a un carácter. Frigate leyó una dos veces y la otra nunca.

De ahí las dos señales de `sugerencias.py`:

- **Corrección**: la misma lectura distinta en `MIN_REPETICIONES` (2) visitas
  o más, y más veces que la guardada. Un error suelto no la dispara; un error
  sistemático o una matrícula mal guardada, sí.
- **Duplicado**: dos registradas a un carácter. Es la que detecta el caso
  real. Además, con dos casi iguales, una lectura dudosa entre ambas no
  reconoce ninguna, por ambigua.

Las lecturas se cuentan por visita (una por coche cerrado, §7), no por
mensaje de Frigate, y se guardan las 8 más frecuentes de cada matrícula. Al
actualizar desde una versión anterior se reconstruyen a partir del
historial. El cálculo es incremental: al cerrar una visita solo se revisa esa
matrícula, y el cruce de duplicados (43 matrículas, ~900 comparaciones) solo
cuando cambia el registro.

**Nunca se corrige solo.** La misma señal aparece si un coche distinto, con
una matrícula a un carácter de una registrada, pasa a menudo: la tolerancia
lo toma por el registrado y, si este tiene «puede abrir», le abriría.
Corregir en silencio le pasaría la identidad y el permiso. Con aviso, ese
caso lo decide una persona, y los avisos serán pocos.

Por eso también «es otro coche» registra la lectura **sin «puede abrir»**
por defecto.

**Dónde se avisa**: en Ajustes → Reparaciones, el sitio de HA para «algo
necesita tu atención», con arreglo en un menú; y en el panel, con los mismos
botones. El evento `matriculas_sugerencia` sale una sola vez por sugerencia:
las ya avisadas se guardan con las detecciones y no se repiten al reiniciar.
Las descartadas se guardan con el registro, porque son una decisión. Al
descargar la integración se quitan sus avisos, porque sin ella no se pueden
resolver; al volver a cargarla se recrean.

## 11. Plan de migración

1. **Fase 1 — en sombra** (esta versión). La integración importa el
   `plates.json`, escucha Frigate, lanza eventos y lleva estadísticas, pero
   nadie la usa todavía. El sistema anterior sigue mandando. Lo que se edite
   en el dashboard antiguo no llega a la integración: antes de la fase 3,
   ejecutar `matriculas.importar` (fusionando) para traerlo.
2. **Fase 2 — panel** en la barra lateral (v0.2.0, §9). El dashboard antiguo
   `gestion_de_matriculas` sigue existiendo hasta la fase 3.
3. **Fase 3 — cambio.** "VTO - Visita unificada" pasa a escuchar
   `matriculas_detectada` en vez del MQTT en bruto y la macro; las
   notificaciones de matrícula nueva llaman a `matriculas.guardar` e
   `matriculas.ignorar`. Después se retiran las piezas de §1.

## 12. Revisión del 08/11/2026 (v0.3.3)

- **`importar` solo para administradores** (`async_register_admin_service`):
  con `reemplazar: true` vacía el registro, y lo podía llamar cualquier
  usuario. El panel no lo usa; los servicios que sí usa (guardar, editar,
  eliminar, ignorar, dejar de ignorar, resolver sugerencias) siguen abiertos
  a todos, como el panel (§9). Una ruta relativa se resuelve en la carpeta
  de configuración (antes, en el directorio del proceso) y solo se aceptan
  ficheros de esa carpeta o de `allowlist_external_dirs`. La comprobación
  propia de HA (`is_allowed_path`) sola no basta: por defecto solo permite
  `www` y las carpetas de medios, y el `plates.json` está en `packages/`.
- **Coincidencia**: lectura tal cual y corregida, y longitud mínima 6 para
  las aproximadas (§3).
- **Poda de desconocidas.** `vistas` crecía sin límite con desconocidas y
  lecturas basura. Al arrancar y una vez al día se olvidan las desconocidas
  vistas una sola vez hace más de 30 días (`DIAS_VISTA_UNICA`) y, si aún
  quedan más de 1.000 (`MAX_VISTAS_DESCONOCIDAS`), las más antiguas. Las
  registradas y las ignoradas no se tocan nunca. Una matrícula eliminada
  vuelve a ser desconocida (conserva sus estadísticas) y entra en la misma
  poda.
- **Reparaciones**: si resolver una sugerencia falla (por ejemplo, alguien
  acaba de registrar la matrícula propuesta), el arreglo se cierra diciendo
  por qué en vez de dar un error sin explicar.
- Menores: una función común para encontrar el almacén de la entrada
  cargada; `OptionsFlowWithReload` en vez del oyente que recargaba;
  `single_config_entry` del manifest en vez de la comprobación a mano;
  `HassKey` para la marca de la ruta estática; una fecha de caducidad
  ilegible ya no rompe la identificación (se toma como no caducada y se
  avisa en el registro).
