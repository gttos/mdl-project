# Reglas de producto — Experiencias

[Índice de reglas](../PRODUCT.md) · Experiencia inicial y posteriores: datos, fechas, creación, edición, eliminación y vinculación con relaciones.

Una **experiencia** conserva qué ocurrió con un Crush en un día civil y pertenece siempre a un único período relacional. Es **independiente** cuando permanece dentro de ese período sin hito porque no registró una situación nueva; «independiente» nunca significa que exista fuera de un período. Cuando sí registra una situación nueva, queda vinculada al hito correspondiente. La experiencia no sustituye al hito: sus datos propios se rigen por este documento y la estructura relacional, por [Relaciones](RELATIONSHIPS.md).

<a id="inventario"></a>
## Inventario funcional de una experiencia

- **RP-EXP-025.** Una experiencia de la beta se compone del siguiente inventario cerrado.

| Tratamiento | Dato exacto | Condición y uso autorizado |
| --- | --- | --- |
| API legible | Identificador de la experiencia | Lo genera el cliente MDL antes de persistir, es inmutable y se reutiliza en reintentos, ediciones, movimientos o vínculos. |
| API legible | Cuenta propietaria | Es inmutable y limita la experiencia a su cuenta propietaria. |
| API legible | Crush propietario | Es obligatorio e inmutable. Una experiencia no cambia de Crush. |
| API legible | Día de la experiencia | Es obligatorio, se conserva como día civil y cumple las reglas cronológicas del Crush. |
| API legible | Satisfacción | Es obligatoria y admite exactamente los enteros 1, 2, 3, 4 o 5. |
| API legible | Emociones | Conjunto opcional de IDs de RP-EXP-029; vacío se representa como `[]`. |
| API legible | Conexión, escucha y deseo posterior | Selecciones opcionales independientes de RP-EXP-029; sin respuesta se representan como `null`. |
| API legible | Autenticidad, seguridad y expresión de límites | Selecciones opcionales independientes de RP-EXP-029; sin respuesta se representan como `null`. |
| Administrado por el sistema | Correlación de una acción compuesta | Une la experiencia con el bloque inicial o con un cambio relacional registrado en la misma acción. No es editable ni visible como contenido de la experiencia. |
| Administrado por el sistema | Período al que pertenece | Es obligatorio e identifica el único período que contiene la experiencia. |
| Derivado por la API | Hito vinculado | Sólo tiene valor cuando la experiencia registra una situación nueva dentro de su período. La asociación explícita identifica el hito; la coincidencia de fechas por sí sola nunca crea ese vínculo. |
| Administrado por el sistema | Fechas técnicas de creación, actualización y eliminación | Sostienen orden, sincronización y ciclo de vida. No sustituyen `date`. |
| Vault opaco | Lugar | Es texto libre obligatorio de hasta 255 caracteres, privado de esa experiencia y sólo se muestra con el Vault desbloqueado. |
| Vault opaco | Descripción | Es el relato libre obligatorio de hasta 5.000 caracteres y sólo se muestra con el Vault desbloqueado. |
| Vault opaco | Reflexión | Es un texto libre opcional de hasta 5.000 caracteres sobre lo aprendido; sin respuesta se representa como `null`. Sólo se muestra con el Vault desbloqueado. |

- **RP-EXP-026.** La estructura funcional legible de una experiencia está formada por su identidad, propiedad, fecha, satisfacción, las siete dimensiones de respuestas estructuradas y sus asociaciones. El contenido privado de su payload Vault está formado exactamente por `place`, `description` y `reflection`; satisfacción y respuestas estructuradas pertenecen exclusivamente a la estructura funcional y no se serializan ni se duplican dentro de ese payload. El dispositivo cifra el payload antes de transferirlo, conserva localmente la entry cifrada y sincroniza con el Vault remoto únicamente ciphertext como copia cifrada recuperable. Sus textos sólo se descifran en la memoria de un dispositivo autorizado que haya desbloqueado o recuperado el mismo Vault; la API funcional interpreta únicamente la estructura de la experiencia.

<a id="inicial"></a>
## Experiencia inicial obligatoria

- **RP-INI-001.** Toda alta de un Crush exige una experiencia inicial completa que explique cómo se conocieron. Su fecha es `met_at`; lugar, descripción y satisfacción son obligatorios. Mientras cualquiera de esos datos falte o sea inválido, el alta no puede confirmarse y la aplicación señala todos los campos que deben corregirse.
- **RP-INI-002.** Lugar, descripción y la reflexión opcional viven exclusivamente dentro del Vault con las garantías de RP-EXP-026. La API interpreta satisfacción y las respuestas estructuradas opcionales, además de fecha y asociaciones. La experiencia inicial utiliza los mismos niveles y catálogos que las posteriores, sin exigir ninguna de las respuestas nuevas.
- **RP-INI-003.** La experiencia inicial forma parte del bloque inicial y queda vinculada al Crush, al período inicial y a su hito inicial.

<a id="contenido"></a>
## Contenido privado de la experiencia

- **RP-VLT-006.** Cada experiencia tiene una única descripción, identificada como `description`, y vive en el payload Vault de esa experiencia.

- **RP-EXP-032.** La reflexión es un texto privado opcional separado del relato y pertenece a la misma experiencia. Se cifra con lugar y descripción; permanece excluida de API legible, analítica y LLM. Su información de protección conserva el significado de RP-EXP-027.
- **RP-EXP-027.** Descripción informa de que su contenido se guarda cifrado y permanece privado entre cuentas. Esa garantía se refiere al relato y se distingue del tratamiento de fechas, satisfacción y respuestas estructuradas.

<a id="niveles"></a>
## Niveles de detalle y respuestas

- **RP-EXP-028.** Cada experiencia admite los niveles acumulativos Breve, Con detalle y Reflexión, con las preguntas 1–2, 1–6 y 1–10 de la tabla. Fecha y lugar quedan fuera de ese conteo. Breve contiene únicamente fecha, lugar, satisfacción y descripción; las emociones se consultan y responden desde Con detalle. Elegir un nivel o consultar opciones conserva las respuestas hasta que la persona las cambie expresamente.

| Nº | Dato | Significado funcional |
|---|---|---|
| 1 | Satisfacción | Valoración global de la experiencia, de 1 a 5. |
| 2 | Descripción | Relato privado de lo ocurrido y de lo que se quiere recordar. |
| 3 | Emociones | Emociones experimentadas durante el encuentro; admite varias, incluidas emociones distintas entre sí. |
| 4 | Conexión | Grado de conexión percibida con la otra persona. |
| 5 | Escucha | Grado en que la persona se sintió escuchada. |
| 6 | Deseo posterior | Qué desea que ocurra después de la experiencia. |
| 7 | Autenticidad | Grado en que pudo mostrarse tal como es. |
| 8 | Seguridad | Percepción de seguridad durante el encuentro. |
| 9 | Límites | Posibilidad de expresar lo que quería y lo que no. |
| 10 | Reflexión | Aprendizaje privado sobre lo que quiere o necesita. |

- **RP-EXP-029.** Los siguientes catálogos son cerrados y comparten IDs entre plataformas e idiomas. Los IDs identifican opciones; no constituyen por sí mismos magnitudes promediables. Satisfacción conserva su escala 1–5. No se añade texto libre para «Otra / Otra cosa».

| Campo | IDs y etiquetas ES / EN |
|---|---|
| `emotion_ids` | 1 Alegría / Joy; 2 Calma / Calm; 3 Ilusión / Excitement; 4 Nervios / Nervousness; 5 Confusión / Confusion; 6 Tristeza / Sadness; 7 Decepción / Disappointment; 8 Otra / Other; 9 No lo sé / Not sure; 10 Deseo / Desire; 11 Enfado / Anger; 12 Miedo / Fear; 13 Vergüenza / Embarrassment. Su significado se define en el [catálogo de emociones](#catalogo-emociones). |
| `connection_id` | 1 Nada / None; 2 Poca / A little; 3 Algo / Some; 4 Bastante / Quite a lot; 5 Mucha / A lot; 6 No lo sé / Not sure. |
| `listening_id`, `authenticity_id` | 1 Nada / Not at all; 2 Poco / A little; 3 A ratos / At times; 4 Bastante / Quite a lot; 5 Mucho / Very much; 6 No lo sé / Not sure. |
| `desired_next_step_id` | 1 Volver a compartir algo / Spend time together again; 2 Tomarme tiempo / Take some time; 3 No continuar / Not continue; 4 No lo sé / Not sure; 5 Otra cosa / Something else. |
| `safety_id` | 1 Sí / Yes; 2 En parte / Partly; 3 No / No; 4 No lo sé / Not sure; 5 No aplica / Not applicable. |
| `boundaries_id` | 1 Sí / Yes; 2 En parte / Partly; 3 No / No; 4 No surgió la ocasión / It did not come up; 5 No lo sé / Not sure. |

- **RP-EXP-030.** Las siete respuestas nuevas y la reflexión son opcionales, sin preselección ni valor inferido. `emotion_ids` admite cualquier subconjunto sin duplicados del catálogo, incluidas emociones mezcladas, y se normaliza por ID ascendente; no se infiere una restricción de exclusividad entre opciones. Las otras seis dimensiones admiten un único ID o `null`. Los IDs deben ser enteros reales del catálogo; no se aceptan booleanos, decimales ni strings numéricos. Elegir «No lo sé», «No aplica» u otra opción explícita es distinto de no responder. Se mantienen los cuatro datos obligatorios y límites de RP-EXP-003.
- **RP-EXP-031.** Alta inicial y posterior guardan todas las respuestas presentes de forma atómica con la estructura existente; las no informadas se inicializan como `[]` o `null`. En edición, omitir una dimensión conserva el valor, `[]` vacía emociones y `null` retira una selección simple. Una selección inválida rechaza toda la acción. Las lecturas confirmadas publican siempre las siete dimensiones con su representación canónica; una clave omitida no se trata como ausencia de respuesta por compatibilidad pre-beta. Los snapshots durables congelan también presencia y valores para reintentos y correcciones.
- **RP-EXP-033.** El nivel inicial es Breve. Elegir otro nivel modifica sólo esa experiencia; cambiar expresamente el nivel habitual modifica una preferencia local separada por cuenta, conservada entre aperturas y retirada al dar de baja la cuenta. Cada Crush utiliza esa misma preferencia de cuenta.
- **RP-EXP-034.** Cambiar de nivel, avanzar o volver conserva respuestas y valores, incluidos los que queden ocultos al guardar. Editar abre un nivel suficiente para consultar todas las respuestas existentes, manteniendo la preferencia habitual. Elegir Reflexión permite responder libremente a las preguntas opcionales. El nivel es una elección de consulta y entrada; las estadísticas utilizan las respuestas guardadas.
- **RP-EXP-035.** Las respuestas de una experiencia conservan independientes situaciones, períodos, hitos, match y valoraciones del Crush. Seguridad, autenticidad y límites son dimensiones distintas. La consulta permite acceder al contexto, lugar, descripción, satisfacción, todas las respuestas y reflexión disponibles, con sus garantías respectivas, sin generar una puntuación compuesta, diagnóstico o interpretación automática.
- **RP-EXP-036.** Las respuestas estructuradas conservan el tratamiento de RP-EXP-026 y quedan excluidas de logs, diagnóstico y analítica de uso. La información de cifrado de Descripción y Reflexión se refiere exclusivamente a esos textos; las aceptaciones y consultas jurídicas mantienen su función propia.

<a id="catalogo-emociones"></a>
### Catálogo y explicaciones de emociones

- **RP-EXP-037.** Cada emoción conserva una identidad común entre plataformas e idiomas, un nombre y una definición breve en español e inglés. El catálogo público de API es la fuente de nombres y definiciones que muestran los clientes; las selecciones guardan únicamente sus IDs. Los IDs 1–9 mantienen su significado y los IDs 10–13 identifican las cuatro emociones añadidas. Cariño queda fuera del catálogo. Las definiciones explican el significado de la opción, sin diagnosticar ni interpretar las respuestas de la persona.

| ID | Definición ES | Definición EN |
|---|---|---|
| 1 | Sensación de felicidad o disfrute durante la experiencia. | A feeling of happiness or enjoyment during the experience. |
| 2 | Sensación de tranquilidad durante la experiencia. | A feeling of calm during the experience. |
| 3 | Entusiasmo o expectativa positiva por lo vivido o por lo que podría pasar. | Excitement or positive anticipation about the experience or what might happen. |
| 4 | Inquietud o tensión ante el encuentro o lo que podía pasar. | Uneasiness or tension about the encounter or what might happen. |
| 5 | Dificultad para entender lo ocurrido o lo que sentías. | Difficulty making sense of what happened or how you felt. |
| 6 | Sensación de pena o desánimo durante la experiencia. | A feeling of sadness or low spirits during the experience. |
| 7 | Desánimo porque lo vivido no coincidió con lo que esperabas. | Feeling let down because the experience did not match your expectations. |
| 8 | Una emoción que no encuentras entre las opciones del catálogo. | An emotion you cannot find among the catalogue options. |
| 9 | Dificultad para identificar o poner nombre a lo que sentiste. | Difficulty identifying or naming what you felt. |
| 10 | Atracción o ganas de intimidad con la otra persona durante la experiencia. | Attraction or a desire for intimacy with the other person during the experience. |
| 11 | Sensación de molestia, irritación o rabia por algo vivido. | Feeling annoyed, irritated or angry about something that happened. |
| 12 | Temor ante algo que percibiste como amenazante durante la experiencia. | Fear of something you perceived as threatening during the experience. |
| 13 | Sensación de apuro o de quedar expuesto ante la otra persona. | Feeling embarrassed or exposed in front of the other person. |

- **RP-EXP-038.** Las preguntas estructuradas ofrecen una explicación breve, disponible en español e inglés, del significado de su dimensión en la tabla de RP-EXP-028. Emociones se refiere a lo sentido durante la experiencia y permite varias respuestas; deseo posterior se refiere a lo que la persona quiere que ocurra después. Escucha, autenticidad, seguridad y límites conservan sus significados independientes. Las explicaciones indican la opcionalidad sin atribuir cifrado de extremo a extremo a las respuestas estructuradas, sin inferir respuestas ni imponer un diagnóstico.

<a id="crear"></a>
## Crear una experiencia

- **RP-EXP-001.** Una experiencia pertenece a un Crush y la combinación (`crush_id`, `date`) es única, incluidos los cambios pendientes conocidos. Por tanto, cada Crush puede tener como máximo una experiencia en un día civil, mientras que dos o más Crushes distintos pueden tener cada uno su propia experiencia en ese mismo día.
- **RP-EXP-002.** Ampliar o corregir lo ocurrido con el mismo Crush en ese mismo día modifica la experiencia existente; no crea una segunda para ese Crush.
- **RP-EXP-003.** Toda experiencia conserva obligatoriamente `date`, `satisfaction_id`, `place` y `description`. `satisfaction_id` admite exactamente los enteros 1, 2, 3, 4 o 5. `place` y `description` son textos libres privados que viven dentro del payload Vault; `place` admite hasta 255 caracteres y `description`, hasta 5.000. No pueden omitirse, quedar vacíos ni superar esos límites al crear o editar una experiencia.
- **RP-EXP-004.** «Añadir experiencia» comienza completando fecha, satisfacción, lugar y descripción. La fecha elegida determina el período y el recorrido permitido. Si pertenece al período vivo, al final del primer paso se ofrece la acción opcional de registrar un cambio de situación: sin activarla, guardar crea una experiencia independiente dentro de ese período; al activarla, un segundo paso obligatorio elige la nueva `RelationshipSituation` y, cuando sea `CLOSED`, su motivo. El guardado crea conjuntamente experiencia e hito con la misma fecha, correlación y vínculo explícito, o no crea ninguna parte si alguna es inválida. Si la fecha pertenece a un período cerrado, sólo permite crear una experiencia independiente dentro de él: no muestra ni permite activar el segundo paso, y la API rechaza cualquier intento de añadir un cambio de situación o hito. La experiencia retrospectiva no reabre el período ni modifica sus hitos o situación. Esta elección por fecha se conserva aunque exista otro período posterior.
- **RP-EXP-005.** Toda experiencia pertenece exactamente a un período relacional y puede quedar vinculada como máximo a un único hito de ese período.
- **RP-EXP-006.** Para ese Crush, el día `met_at` está ocupado por la experiencia inicial obligatoria. Ninguna experiencia posterior del mismo Crush puede crearse en ese día; las experiencias de otros Crushes no ocupan ese espacio.
- **RP-EXP-010.** Cuando no existe un período vivo y la fecha elegida es posterior al cierre del período más reciente, «Añadir experiencia» exige dos pasos y no muestra la pregunta opcional de RP-EXP-004. El primer paso completa fecha, satisfacción, lugar y descripción; el segundo exige elegir una situación inicial admitida por la historia conservada conforme a RP-REL-007. Guardar crea conjuntamente la experiencia, el período nuevo y su hito inicial con la misma fecha, correlación y vínculo explícito. La experiencia no puede confirmarse por separado y, si cualquier parte es inválida, no se crea ninguna. Elegir una fecha dentro de un período cerrado utiliza el recorrido retrospectivo de RP-EXP-004, sin abrir otro período ni exigir una situación.
- **RP-EXP-011.** «Añadir experiencia» limita su selector a las fechas que permite la historia confirmada del Crush y nunca a fechas futuras. Una experiencia independiente admite los días libres del período al que pertenece la fecha: después de `start_date` y, si está cerrado, antes de `end_date`, cuyos propios días ya contienen las experiencias de inicio y cierre. También puede utilizar los días posteriores al último cierre mediante RP-EXP-010. Los huecos entre períodos históricos no admiten crear una experiencia ni insertar un período. Para un cambio no terminal dentro del período vivo, el mínimo es el día posterior al último hito; para cerrar, es el día posterior a la fecha más reciente entre el último hito y todas las experiencias ya contenidas en ese período. Para abrir otro período, es el día posterior al cierre más reciente. El máximo es el día civil local de RP-ID-006. Cambiar la fecha, la intención o el destino actualiza el recorrido y los días permitidos sin sustituir silenciosamente una fecha elegida: si resulta inválida, se señala y exige corregirla. Los días ocupados, incluidos los cambios pendientes conocidos, continúan excluidos por RP-EXP-001. Antes de completar el resto del formulario, la interfaz informa del intervalo aplicable, de si la experiencia permanece en un período cerrado o exige uno nuevo y de cualquier bloqueo por ausencia de fechas disponibles; la explicación está disponible al utilizar el selector, sin depender de llegar al final del formulario. La validación local y de API permanece como defensa.

<a id="editar"></a>
## Editar una experiencia

- **RP-EXP-012.** Una experiencia confirmada puede editarse sin límite de antigüedad. Si es independiente, su fecha puede atravesar uno o varios hitos del mismo período, pero nunca salir de él: no puede quedar antes de `start_date` ni después de `end_date` cuando esté cerrado, y debe respetar hoy, `met_at` y la regla de una experiencia por Crush y día civil. Moverla no la reasigna a otro período.
- **RP-EXP-013.** Desde «Editar experiencia» puede corregirse la fecha de una experiencia vinculada a un hito, también cuando éste sea histórico, con la excepción inicial de RP-EXP-014. La experiencia y su hito se desplazan conjuntamente en una única operación: conservan identidad, período, vínculo, correlación, orden, situación y motivo. La fecha resultante es estrictamente posterior al hito anterior y anterior al siguiente del mismo Crush, cuando existan; respeta hoy y la unicidad por Crush y día. Mover el hito inicial de un período posterior actualiza conjuntamente su `start_date`; mover un cierre actualiza su `end_date`. El movimiento no deja otras experiencias fuera de su período ni solapa períodos, y no mueve, elimina ni reasigna otros registros para hacerlo posible. Se actualizan las proyecciones y fechas derivadas en la misma operación, o se rechaza completa sin cambios parciales. El selector muestra los límites permitidos y los días ocupados antes de confirmar. Editar los demás datos de la experiencia no mueve ni reescribe el hito. «Corregir situación» conserva su fecha informativa conforme a RP-HIT-007 y no ofrece este cambio de fecha.
- **RP-EXP-014.** La fecha de la experiencia inicial no se edita desde la propia experiencia: siempre coincide con `met_at` y se actualiza conjuntamente cuando esa fecha se corrige válidamente desde el Crush.
- **RP-EXP-015.** Una experiencia posterior no puede convertirse en experiencia inicial ni moverse a `met_at`, porque ese día conserva siempre la experiencia obligatoria del bloque inicial.
- **RP-EXP-016.** Una experiencia independiente puede moverse de un lado a otro de un hito de su mismo período y su contexto relacional se recalcula para la nueva fecha. No puede moverse al mismo día civil de un hito porque ese día ya contiene la experiencia vinculada a ese hito. El movimiento nunca crea un vínculo, otro hito ni un cambio de período.
- **RP-EXP-017.** La beta no ofrece una acción independiente para cambiar las asociaciones de una experiencia. No puede separarse de su período ni vincularse o desvincularse manualmente de un hito. Una experiencia vinculada sólo queda independiente cuando se conserva al eliminar su hito conforme a RP-HIT-009.
- **RP-EXP-018.** Un rechazo identifica el campo o la acción afectada y la causa de manera comprensible, tanto si se detecta antes de guardar como si la API lo confirma después durante la sincronización, y nunca anuncia un éxito inexistente. Las causas deterministas que la persona puede corregir forman un catálogo cerrado: API publica únicamente un código estructurado estable y su campo asociado, y el cliente conserva ese código, lo traduce localmente y guía la corrección en la hoja de estado y en el formulario. La interfaz nunca muestra el código, el mensaje libre del servidor ni texto de una excepción; una causa desconocida conserva una explicación genérica y no se convierte en éxito.

<a id="eliminar"></a>
## Eliminar una experiencia

- **RP-EXP-019.** Una experiencia independiente puede eliminarse sin límite de antigüedad y sin eliminar su período. Una experiencia vinculada no utiliza esta acción independiente: su borrado se rige por RP-EXP-020.
- **RP-EXP-020.** Iniciar el borrado desde una experiencia vinculada solicita siempre eliminar conjuntamente la experiencia y su hito. La elegibilidad latest-only y el alcance atómico de la operación —«Eliminar cambio y experiencia» o «Eliminar período»— se rigen exclusivamente por RP-HIT-009 y RP-HIT-010. Si esas condiciones no se cumplen, no se elimina ninguna parte.
- **RP-EXP-021.** La experiencia inicial no puede eliminarse de manera independiente ni ofrece esa acción. Puede editarse; sólo el borrado completo del Crush retira el bloque inicial y toda su historia.
- **RP-EXP-022.** Una experiencia independiente confirmada puede eliminarse aunque exista otro cambio pendiente que no la afecte. Una experiencia vinculada a un hito no puede eliminarse mientras una operación pendiente pueda alterar cuál es el último elemento relacional; primero se resuelve esa operación y después se revalida la elegibilidad latest-only.
- **RP-EXP-023.** Una experiencia pendiente que nunca se envió o fue rechazada sin cambios puede descartarse. Si pudo haber sido aceptada, debe comprobarse primero su resultado.
- **RP-EXP-024.** El contenido privado de una experiencia eliminada sigue las reglas de retirada y destrucción de [Vault](VAULT.md) y [Tareas automáticas y plazos](DATA_LIFECYCLE.md#tareas).

Las opciones de cambio relacional se rigen por [Relaciones](RELATIONSHIPS.md#trayectos). Registrar un cambio no amplía los trayectos ni permite corregir la situación de un hito histórico. El movimiento conjunto de fechas conserva exclusivamente el alcance de RP-EXP-013.

<a id="escenarios-fechas"></a>
## Escenarios de fechas y períodos

| ID | Dado / Cuando / Entonces | Regla |
|---|---|---|
| GWT-EXP-FECHA-01 | Dado un período cerrado y un día libre dentro de él, al añadir una experiencia se crea sólo esa experiencia, sin reabrir el período ni cambiar hitos o situaciones; la app no muestra el paso de relación. | RP-EXP-004/011, RP-REL-003 |
| GWT-EXP-FECHA-02 | Dada una fecha dentro de un período cerrado, enviar también un cambio de situación o un hito rechaza toda la creación, sin mutaciones parciales. | RP-EXP-004, RP-REL-003/005 |
| GWT-EXP-FECHA-03 | Dada una fecha posterior al último cierre sin período vivo, guardar exige una situación inicial y confirma juntos experiencia, período e hito inicial; sin situación no se crea ninguna parte. | RP-EXP-010 |
| GWT-EXP-FECHA-04 | Dada una fecha ocupada, futura o situada en un hueco entre períodos históricos, no se crea una experiencia ni se fabrica un período; la interfaz explica la restricción junto al selector. | RP-EXP-001/011, RP-ID-006 |
| GWT-EXP-FECHA-05 | Dada una experiencia vinculada a un hito histórico con fecha libre entre sus hitos vecinos, editar su fecha mueve experiencia e hito juntos sin alterar orden, situación, motivo ni asociaciones. | RP-EXP-013 |
| GWT-EXP-FECHA-06 | Dada una fecha que cruza un hito vecino, ocupa otro día registrado o deja otra experiencia fuera de su período, el movimiento se rechaza completo y conserva las fechas y datos anteriores. | RP-EXP-001/013 |
| GWT-EXP-FECHA-07 | Al mover válidamente un inicio de período posterior o un cierre, experiencia, hito y límite del período cambian conjuntamente, conservando las demás experiencias y las proyecciones coherentes. | RP-EXP-013 |
| GWT-EXP-FECHA-08 | La experiencia inicial mantiene su fecha bloqueada desde Editar experiencia; corregir el encuentro desde el Crush actualiza el bloque inicial conforme a sus reglas. | RP-EXP-014, RP-CRU-008 |
| GWT-EXP-FECHA-09 | Corregir situación mantiene la fecha como información y conserva la elegibilidad latest-only; poder mover una fecha histórica desde la experiencia no habilita corregir su situación. | RP-EXP-013, RP-HIT-002/007 |
| GWT-EXP-FECHA-10 | Ante dos escrituras concurrentes o un reintento cuya fecha dejó de estar libre o dentro del rango, se revalida la historia vigente y se conserva la atomicidad e identidad de la operación, sin duplicar experiencias ni hitos. | RP-EXP-001/013/018 y Sync |

### Escenarios de aceptación de la explicación de Descripción

| ID | Dado / Cuando / Entonces | Regla |
|---|---|---|
| GWT-ODM-20 | Consultar Descripción informa de su cifrado y privacidad sin atribuirlos a la estructura legible. | RP-EXP-027 |

<a id="escenarios-niveles"></a>
## Escenarios de niveles, respuestas y lectura

| ID | Dado / Cuando / Entonces | Regla |
|---|---|---|
| GWT-EXP-D01 | Dado el catálogo, al consultarlo en ES/EN se obtienen los mismos IDs y opciones cerradas; no se devuelven selecciones de cuentas. | RP-EXP-029 |
| GWT-EXP-D02 | Elegir Breve muestra sólo fecha, lugar, satisfacción y descripción; Con detalle y Reflexión añaden las preguntas hasta los niveles 2/6/10, con emociones desde Con detalle, sin respuestas inferidas ni cambio relacional implícito. | RP-EXP-028/030/035 |
| GWT-EXP-D03 | Dado un conjunto de emociones o una selección simple, al validar se permiten sólo los tipos/IDs canónicos; duplicados y valores inválidos rechazan la acción sin I/O de escritura. | RP-EXP-029/030 |
| GWT-EXP-D04 | Dada un alta inicial o posterior, al guardar se confirman juntas estructura y respuestas; la lectura presenta las siete dimensiones incluso sin respuesta. | RP-EXP-031, RP-INI-001..003 |
| GWT-EXP-D05 | Dada una experiencia confirmada, al editar se distingue omisión, `[]`, `null` y sustitución sin borrar otras dimensiones ni modificar identidad o asociaciones. | RP-EXP-031 |
| GWT-EXP-D06 | Cambiar de nivel o volver conserva las respuestas y editar permite consultarlas todas. | RP-EXP-028/034 |
| GWT-EXP-D07 | Dada la preferencia de una cuenta, al cambiar nivel sólo para una experiencia no cambia la habitual; la acción explícita y Ajustes sí la cambian y el relanzamiento la conserva sin cruzarla a otra cuenta. | RP-EXP-033 |
| GWT-EXP-D08 | Lugar, descripción y reflexión permanecen cifrados y separados de satisfacción y respuestas legibles. | RP-EXP-026/027/032/036 |
| GWT-EXP-D09 | Dada una escritura offline o ambigua, al relanzar/reintentar/corregir se reutilizan IDs, snapshot, presencia de cambios y `operationId`; no se reconstruye desde una lectura posterior ni se pierde lo oculto. | RP-EXP-031/034 y Sync |
| GWT-EXP-D10 | Dadas respuestas y texto en dos cuentas, al bloquear/cambiar cuenta una respuesta tardía no publica contenido ni preferencias de la anterior; logs/analítica no reciben respuestas o textos. | RP-ID-007, RP-EXP-036 |
| GWT-EXP-D16 | Consultar una experiencia permite acceder a todas sus respuestas y textos, conservando contexto, acciones y datos. | RP-EXP-035 |
| GWT-EXP-D17 | Dado el catálogo de emociones, al consultarlo en ES/EN se mantienen los IDs 1–9 y se ofrecen 10–13 con sus nombres y definiciones, sin Cariño ni selecciones personales. | RP-EXP-029/037 |
| GWT-EXP-D18 | Dada una experiencia con emociones guardadas, editar abre al menos Con detalle; volver a Breve y guardar conserva las emociones mientras la persona no las retire expresamente. | RP-EXP-028/031/034 |
| GWT-EXP-D19 | Al consultar la ayuda de una pregunta estructurada en ES/EN se distingue su significado y opcionalidad, y las definiciones de emociones proceden del catálogo público sin interpretar la respuesta. | RP-EXP-037/038 |
