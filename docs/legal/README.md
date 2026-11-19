# Expediente legal y de privacidad de MDL

> **Destinatario:** abogado, DPO o especialista en privacidad que no conoce MDL.
> **Fecha de corte documental:** 17 de noviembre de 2026.
> **Modelo descrito:** beta activa mediante iOS y API, con Vault E2EE, verificación de email, Sign in with Apple y relaciones por situaciones, períodos e hitos. Android permanece fuera de esta beta.
> **Naturaleza:** catálogo jurídico canónico, estado de aprobación y entrada al expediente explicativo.

## Propósito

Este documento es la única fuente del estado jurídico de MDL. Reúne las reglas y textos ya revisados y aprobados por Legal, junto con la evidencia operativa que MDL debe terminar de comprobar antes de distribuir la beta. Los anexos explican qué hace MDL, qué personas y datos intervienen, dónde se guardan, quién puede leerlos y cómo se protegen, pero no mantienen un estado jurídico separado.

El expediente describe el contrato funcional final de la beta. La evidencia de despliegue, configuración y operación se conserva separada: este documento no la sustituye ni convierte una decisión de Product en una conclusión jurídica.

## Autoridad y estados

Cada regla jurídica utiliza un identificador `LEG-*`. Una feature que cambie su ámbito debe citarla y conservar su criterio. Los estados significan:

| Estado | Significado |
|---|---|
| **DEFINIDA** | Hecho de Producto u operación fijado por el responsable y utilizado como entrada del análisis jurídico; no requiere que Legal elija el comportamiento del producto. |
| **APROBADA** | Existe criterio jurídico recibido y el contenido es obligatorio hasta una nueva revisión expresa. |
| **APROBADA CON CONDICIÓN** | Existe criterio jurídico, pero su uso exige cumplir la condición indicada. |
| **FUERA DE BETA** | No afecta al tratamiento activo; debe resolverse antes de activar la función futura. |
| **EVIDENCIA OPERATIVA** | El criterio está definido y falta comprobar implementación, proveedor o entorno; no es una pregunta jurídica. |

Sólo esta tabla mantiene el estado. Los planes, las reglas de Producto y los anexos jurídicos enlazan el identificador aplicable sin copiar su aprobación.

## Registro jurídico canónico

### Organización y alcance

| ID | Estado | Criterio o cuestión vigente |
|---|---|---|
| **LEG-ORG-001** | DEFINIDA | El responsable del tratamiento es Santiago, que actúa como persona física y no mediante una sociedad. Sus datos identificativos completos se incorporan a los textos jurídicos definitivos. |
| **LEG-ORG-002** | DEFINIDA | La beta y el lanzamiento inicial se limitan a España. La publicación en App Store se configura únicamente para España. El acceso a TestFlight se limita operativamente a testers seleccionados para España mediante invitación controlada, sin enlace público abierto, porque TestFlight no ofrece un criterio geográfico de admisión. Los textos, derechos y autoridad competente se preparan para este alcance territorial. |
| **LEG-ORG-003** | APROBADA | Legal cerró la revisión de la beta sin exigir la designación de un Delegado de Protección de Datos. El alcance debe revisarse de nuevo si cambia materialmente la escala o la naturaleza del tratamiento. |
| **LEG-ORG-004** | DEFINIDA | MDL dispone de tres buzones diferenciados: `privacy` es el contacto público para privacidad y ejercicio de derechos; `support` se utiliza para asistencia del producto; `no-reply` se reserva para comunicaciones automáticas sin recepción de respuestas. Las direcciones completas deben figurar donde corresponda en los textos y comunicaciones definitivos. |
| **LEG-ORG-005** | DEFINIDA | No se designa un representante adicional. Santiago actúa directamente como responsable persona física y el buzón `privacy` funciona como canal público de contacto; cualquier exigencia jurídica de otra figura deberá ser indicada expresamente por Legal. |
| **LEG-AGE-001** | DEFINIDA | La beta es exclusivamente para personas mayores de 18 años. El registro exige declarar la fecha de nacimiento e impide continuar cuando la edad resultante es inferior a 18 años. |
| **LEG-AGE-002** | APROBADA | Para el alcance de la beta, la fecha de nacimiento declarada y el bloqueo de quienes indiquen una edad inferior a 18 años constituyen una comprobación proporcionada y jurídicamente suficiente. No se solicita documentación de identidad para verificar la edad. |

### Personas, datos y transparencia

| ID | Estado | Criterio o cuestión vigente |
|---|---|---|
| **LEG-BASE-001** | APROBADA | Legal establece el consentimiento prestado al acceder y darse de alta en la aplicación como base para los tratamientos principales de los datos de la persona usuaria y de los datos estructurados no identificativos de los Crushes a los que puede acceder la administración. Cada alta exige la aceptación expresa de los Términos y de la Política de Privacidad. |
| **LEG-BASE-002** | APROBADA CON CONDICIÓN | Legal recibió antes de emitir su trabajo la descripción completa de Sentry, PostHog y los tratamientos técnicos de la beta, y los tuvo en cuenta en la PIA, los Términos y la Política. Se consideran cubiertos mientras producción mantenga la configuración y minimización comunicadas; una ampliación de datos, finalidad, proveedor o seguimiento exige nueva revisión. Las obligaciones legales y el ejercicio o defensa de reclamaciones se aplican únicamente cuando correspondan. |
| **LEG-REL-001** | APROBADA | Legal revisó y aceptó el listado actual completo de situaciones, match, cierres, experiencias, satisfacción, ratings, rasgos, respuestas estructuradas e inferencias del modelo relacional. La aprobación no comprende campos nuevos ni un uso distinto de los descritos. |
| **LEG-TER-001** | APROBADA | Legal cerró la revisión con la arquitectura actual: MDL no puede buscar a una tercera persona por su identidad, confirmar si aparece en un diario ni acceder a sus datos identificativos, porque permanecen dentro del Vault cifrado. Las solicitudes llegan por `privacy` y se atienden sin crear una capacidad administrativa de búsqueda ni revelar la existencia o el contenido del diario de otra persona. |
| **LEG-EIPD-001** | APROBADA CON CONDICIÓN | Legal considera definitiva la evaluación entregada y no solicita otra evaluación. El riesgo residual queda clasificado como bajo siempre que se compruebe que todas las medidas de seguridad comunicadas y utilizadas para reducirlo están efectivamente implantadas. |
| **LEG-EIPD-002** | EVIDENCIA OPERATIVA | Completar antes de la beta la comprobación reproducible de todas las medidas de seguridad declaradas a Legal y conservar evidencia suficiente para confirmar la condición de `LEG-EIPD-001`. |
| **LEG-TRN-001** | APROBADA | Los textos finales entregados por Legal incorporan la explicación comunicada sobre Vault/E2EE, email cifrado recuperable, fotografías locales cifradas, recovery, dispositivo único y estructura legible por API. No queda otra redacción pendiente para la beta. |
| **LEG-DER-001** | APROBADA | Legal cerró el procedimiento de derechos y portabilidad respetando que el backend no puede descifrar el Vault ni crear una vía administrativa para hacerlo. |
| **LEG-DOC-001** | APROBADA | Legal ha entregado los Términos y la Política de Privacidad de la beta. La aplicación exige su aceptación expresa en cada alta de cuenta. |
| **LEG-DOC-002** | APROBADA | Legal entregó el paquete definitivo de textos de la beta. MDL aplica esos textos en registro, onboarding, comunicaciones y disclosures de distribución, y conserva la evidencia versionada de aceptación definida. |

### Conservación, baja y restauración

| ID | Estado | Criterio o cuestión vigente |
|---|---|---|
| **LEG-RET-001** | APROBADA | Legal revisó y aceptó el calendario vigente de conservación para OTP, eventos, logs, seguridad, auditoría, aceptaciones, feedback, proveedores y expedientes. |
| **LEG-INA-001** | APROBADA | Legal revisó y aceptó el cierre por 18 meses de inactividad, el aviso previo de 20 días y el tratamiento previsto cuando la entrega del aviso falla definitivamente. |
| **LEG-BAJ-001** | APROBADA CON CONDICIÓN | Legal aprobó el alcance del borrado integral, incluidos proveedores y copias recuperables identificables. La comprobación de su aplicación efectiva forma parte de `LEG-EIPD-002`. |
| **LEG-BAJ-002** | APROBADA | Legal aceptó la vía excepcional de baja solicitada por email, con acreditación manual, revisión individual y conservación operativa definida. |
| **LEG-BCK-001** | DEFINIDA | La revisión jurídica de restauración y comunicación está cerrada. La resolución de preparaciones inconclusas se define en RP-BCK-008 y los avisos inciertos o perdidos no se reenvían conforme a RP-BCK-009. No queda una decisión jurídica o funcional abierta en este ámbito. |

### Proveedores, observabilidad e incidentes

| ID | Estado | Criterio o cuestión vigente |
|---|---|---|
| **LEG-PRV-001** | EVIDENCIA OPERATIVA | Obtener y archivar como evidencia los DPA, subencargados, regiones, transferencias y condiciones de AWS, PostHog Cloud EU, Sentry EU, Cloudflare y Apple/TestFlight. La revisión jurídica está cerrada; sólo una discrepancia material o un cambio de proveedor reabre el análisis. Un plan de pago sólo se contrata si se identifica una ventaja contractual, de privacidad, seguridad o soporte concreta. |
| **LEG-OBS-001** | APROBADA CON CONDICIÓN | La revisión jurídica entregada incluye la configuración comunicada de PostHog y Sentry: analítica y diagnóstico técnico minimizados, sin contenido privado ni IP enviada por MDL y con los plazos definidos para la beta. La aprobación no cubre eventos, identificadores, capturas, replay, perfiles, finalidades o retenciones adicionales. Los DPA, regiones y configuraciones efectivas permanecen como evidencia operativa en `LEG-PRV-001`. |
| **LEG-INC-001** | APROBADA CON CONDICIÓN | Legal aprobó el marco de respuesta a incidentes, incluidos autoridad, momento de conocimiento, evaluación, comunicación y conservación del expediente. La comprobación del manual operativo y de sus controles forma parte de `LEG-EIPD-002`. |
| **LEG-FDB-001** | APROBADA | Legal revisó y aceptó el tratamiento del feedback durante la beta y su tratamiento al finalizarla. |
| **LEG-SEC-001** | EVIDENCIA OPERATIVA | Recibir el informe del pentest externo cuando esté disponible, revisar sus resultados y gestionar los hallazgos que afecten a una medida de seguridad declarada o a una condición de lanzamiento. Legal confirma que el pentest no es una condición jurídica previa para iniciar la beta cerrada; el momento de inicio de esa beta es una decisión empresarial. |

### Web y leads

| ID | Estado | Criterio aprobado |
|---|---|---|
| **LEG-LEAD-001** | APROBADA | El formulario exige aceptación expresa de Términos y Política. Conserva email cifrado recuperable, idioma, fecha/hora, versiones y evidencia de aceptación; no conserva IP. Permite un aviso de beta y uno de lanzamiento, sin newsletter ni campañas periódicas. El lead se conserva hasta oposición y debe disponer de un mecanismo efectivo de baja. |

### Funciones futuras

| ID | Estado | Condición antes de activar |
|---|---|---|
| **LEG-FUT-001** | FUERA DE BETA | Estadísticas agregadas entre cuentas: finalidad, base, población, campos, umbrales, supresión, acceso, actualización, retención y riesgo de reidentificación. |
| **LEG-FUT-002** | FUERA DE BETA | Acceso con Google y distribución Android: proveedor, disclosure, conservación, Google Play y validación jurídica final. |
| **LEG-FUT-003** | FUERA DE BETA | Integración LLM: finalidad, contexto mínimo, proveedor, consentimiento, retención y exclusión de contenido Vault no autorizado. |
| **LEG-FUT-004** | FUERA DE BETA | Señales de dispositivo, atestación o detección de manipulación que pudieran tratar datos personales o modificar la transparencia. |

## Resumen ejecutivo

MDL es una aplicación privada sobre vínculos y experiencias afectivas. La beta activa se distribuye mediante iOS y API; Android permanece en desarrollo para una distribución posterior. Gran parte de la información se refiere a terceras personas que normalmente no tienen cuenta y algunos campos permiten inferencias sobre vida afectiva o sexual.

El modelo de lanzamiento separa:

1. **Cuenta:** UUID, fecha completa de nacimiento declarada, IDs opcionales de género y país, plan y estados técnicos. El email se conserva cifrado pero recuperable por la API para las operaciones autorizadas, junto con un índice exacto no reversible; la contraseña sólo existe como verificador no reversible cuando la cuenta dispone de ella. Nombre y teléfono no forman parte del perfil de cuenta.
2. **Estructura funcional legible por API:** IDs, fechas, catálogos del Crush, valoraciones, satisfacción, siete dimensiones de respuestas de experiencias, situaciones relacionales, períodos, hitos, motivos de cierre, asociaciones y proyecciones de match necesarias para reglas, Timeline y estadísticas personales.
3. **Contenido privado E2EE:** nombre, género, profesión, WhatsApp, redes y cumpleaños del Crush, además de lugar, descripción y reflexión opcional de cada experiencia. El cliente lo cifra antes de transferirlo; API/MySQL conserva ciphertext y metadata, no VMK ni plaintext. S3 no almacena el Vault de texto de la beta. El [inventario maestro](02_MDL_Inventario_Maestro_Datos.md#4-experiencias) distingue las respuestas legibles por API de esos textos privados.
4. **Fotos locales cifradas:** después de eliminar metadatos, se conservan exclusivamente como contenedores cifrados en el dispositivo; la clave se deriva localmente de la VMK, el plaintext sólo existe temporalmente con el Vault desbloqueado y no existe copia ni recuperación remota.
5. **Datos de seguridad y proveedores:** IP, user agent, eventos, trazas, email cifrado recuperable y metadata técnica según cada finalidad aprobada.
6. **Leads de la web pública:** email cifrado recuperable, índice exacto no reversible y evidencia versionada de aceptación de Términos y Política, sin IP ni `user_agent`; se utiliza únicamente para los avisos de beta y lanzamiento y se conserva hasta la oposición.

El modelo relacional utiliza un catálogo cerrado de diez `RelationshipSituation`, períodos e hitos. Cada hito tiene exactamente una experiencia vinculada; períodos e hitos no poseen texto ni payload Vault propios. El Crush conserva `match_status_id` (`UNKNOWN`, `MATCH` o `NO_MATCH`) y, cuando existe, la primera situación y fecha de match. Esta estructura puede revelar o permitir inferir intimidad aunque no exista texto legible en backend.

## Cuestión crítica sobre “anonimización”

El modelo objetivo exige la eliminación íntegra de cuenta, diario y copias recuperables identificables conforme a [RP-BAJ-017..019](../rules/DATA_LIFECYCLE.md#baja), sin conservar una fuente seudonimizada para agregados. Incluye aceptaciones y recibos vinculables a la persona; no presume una excepción probatoria. La implementación vigente y la configuración efectiva de backups, versiones, réplicas y proveedores están pendientes de alineación y verificación. Este expediente describe el objetivo y no acredita ejecución, aprobación jurídica ni publicación de esa promesa. Cualquier tratamiento agregado futuro requiere una nueva definición y revisión profesional; quitar identificadores directos no demuestra anonimato.

## Orden de lectura

| Orden | Documento | Pregunta principal |
|---|---|---|
| 1 | [Contexto y entidades](01_MDL_Contexto_Producto_Entidades.md) | ¿Cómo funciona MDL y qué personas/entidades intervienen? |
| 2 | [Inventario de datos](02_MDL_Inventario_Maestro_Datos.md) | ¿Qué se procesa, dónde, para qué y quién puede leerlo? |
| 3 | [Vault y seguridad](03_MDL_Vault_Almacenamiento_Seguridad.md) | ¿Qué protege E2EE, qué metadata queda visible y qué debe demostrarse? |
| 4 | [Ciclo de vida y derechos](04_MDL_Ciclo_Vida_Retencion_Derechos.md) | ¿Cómo se actualiza, conserva, borra y atiende derechos? |
| 5 | [Guía de auditoría](05_MDL_Auditoria_Juridica.md) | ¿Qué decisiones y entregables se piden a la asesoría? |
| Anexo | [Respuesta a incidentes](anexos/respuesta-incidentes.md) | ¿Cómo clasificar, investigar y escalar una posible brecha? |

Como contexto funcional complementario puede consultarse el [blueprint de producto](../product/business-blueprint.md). Las reglas canónicas permanecen en [`PRODUCT.md`](../PRODUCT.md), [`VAULT.md`](../VAULT.md), [`TIMELINE.md`](../TIMELINE.md) y [`STATISTICS.md`](../STATISTICS.md).

## Cómo interpretar el expediente

- **Modelo de lanzamiento:** comportamiento funcional de la beta descrita.
- **Regla técnica observada:** configuración o comportamiento contrastado con código; Legal todavía puede exigir un cambio.
- **Evidencia pendiente:** configuración, prueba o contrato que operaciones debe aportar.
- **Aprobación jurídica:** criterio ya cerrado por Legal para el alcance descrito.
- **Fuera de beta:** no forma parte del tratamiento activo aunque exista infraestructura parcial.

E2EE reduce la exposición del contenido privado, pero no elimina el tratamiento de datos estructurales, metadata, cuenta, dispositivo, proveedores ni información sobre terceras personas.

El cifrado local de fotografías forma parte de la implementación candidata de iOS. Su validación física y operativa pre-beta sigue siendo obligatoria; la documentación no la presenta como evidencia de una distribución todavía no realizada.

## Condición de uso externo

La revisión jurídica y los textos de la beta están cerrados. Este expediente interno no sustituye los textos públicos ni certifica por sí solo el funcionamiento real: antes de distribuir deben completarse `LEG-EIPD-002` y `LEG-PRV-001`. `LEG-SEC-001` se conserva como seguimiento operativo y no como condición jurídica previa para iniciar la beta cerrada. Sólo un cambio material de producto, datos, finalidad, proveedor, escala o territorio reabre la revisión con Legal.
