# 3. Vault, almacenamiento y seguridad

> Modelo funcional objetivo de la beta a 21 de septiembre de 2026. No equivale a auditoría criptográfica, certificación ni evidencia de despliegue.

## 1. Garantía central

El cliente genera una VMK aleatoria de 32 bytes por Vault y cifra el contenido privado con AES-256-GCM antes de transferirlo. API/MySQL conserva ciphertext, encapsulaciones y metadata necesaria, sin VMK en claro ni una operación para descifrar el contenido.

El contenido Vault de la beta está cerrado a:

- Crush: nombre, género, profesión, WhatsApp, Instagram, Facebook, Snapchat, TikTok y cumpleaños sin año;
- Experience: `place`, `description` y la reflexión opcional `reflection`.

Períodos e hitos relacionales no tienen payload Vault ni texto propio. La explicación de cada hito pertenece a la descripción de su experiencia obligatoria.

El email de la cuenta se cifra en el servidor fuera del Vault. La API puede recuperarlo sólo para operaciones autorizadas de cuenta y utiliza un índice exacto no reversible para buscar y garantizar unicidad. Fecha de nacimiento, género/país opcionales y estados de cuenta permanecen como estructura legible autorizada.

## 2. Qué protege y qué no

| Protegido por Vault E2EE | Fuera del Vault E2EE |
|---|---|
| nombre, género, profesión, WhatsApp, redes y cumpleaños del Crush | email cifrado recuperable, perfil de cuenta y método Apple |
| lugar, descripción y reflexión de experiencias | IDs, fechas, satisfacción, respuestas estructuradas de experiencias, países, Ducky, ratings, rasgos y asociaciones |
| snapshots e intenciones privadas cifradas | situaciones, períodos, hitos, motivos de cierre, match y estadísticas personales |
| ciphertext remoto en MySQL frente a lectura sin VMK | IP, user agent, rutas, trazas y eventos de seguridad |
| contenido privado durante transporte y almacenamiento remoto | fotos fuera del Vault remoto, pero cifradas localmente con una clave dedicada derivada de la VMK |

E2EE no protege un dispositivo desbloqueado comprometido, capturas realizadas por la persona, instrumentación insegura, secretos de recovery expuestos ni un atacante que controle simultáneamente extremos suficientes.

La información de cifrado de Descripción y Reflexión se refiere a esos textos y no a las siete respuestas estructuradas, que la API interpreta para el diario y sus estadísticas personales. Reflexión queda excluida de API legible, estadísticas, analítica y LLM; las respuestas estructuradas quedan excluidas de logs, diagnóstico y analítica de uso. El inventario exacto está en [Experiencias](02_MDL_Inventario_Maestro_Datos.md#4-experiencias).

## 3. Claves y recuperación

- Una VMK se genera por Vault en el cliente.
- El material local se separa por cuenta/Vault y se guarda bajo controles seguros del dispositivo.
- Cambiar de cuenta no reutiliza una VMK residual.
- La VMK sólo existe en claro durante operaciones autorizadas del dispositivo.
- La contraseña del Vault deriva una clave mediante Argon2id con el perfil interoperable aprobado.
- La frase de 24 palabras usa una encapsulación independiente con PBKDF2-SHA512.
- Ambos mecanismos recuperan la misma VMK y el mismo inventario.
- La infraestructura QR/recovery-key no se ofrece como tercer método normal de beta.

Soporte nunca solicita contraseña, frase ni VMK. Perder ambos métodos puede volver irrecuperable el contenido.

## 4. Unidad de cifrado, identidad y límites

Un blob `text` contiene el payload privado completo de un Crush o Experience. La identidad lógica es `(entryType, entityId, revision)` y un lookup token HMAC derivado con la VMK enlaza la entidad funcional con sus revisiones sin revelar contenido.

API conserva un binding único e inmutable por entidad privada. El token no aparece en logs, errores, analítica ni interfaces de soporte. Una revisión nueva se confirma antes de retirar la anterior; esa coexistencia es transitoria y no constituye un historial de usuario.

Límites funcionales:

- máximo de 65.536 bytes de ciphertext por objeto;
- capacidad lógica de 25 MiB por cuenta;
- aviso al alcanzar 20 MiB;
- sólo se bloquean operaciones que aumenten la ocupación;
- una sustitución reserva únicamente su crecimiento respecto de la versión vigente;
- reintentar la misma operación no duplica la reserva;
- una capacidad no confirmada caduca a las 24 horas, deja de consumir cuota y su objeto/metadata se limpia automáticamente.

La API puede detectar errores o abuso mediante bytes, reservas, cantidad/antigüedad de subidas incompletas, ritmo de operaciones, fallos de verificación y revisiones anómalas. No descifra ni clasifica el contenido; la cantidad de Crushes o experiencias por sí sola no constituye abuso.

## 5. Escritura y recovery

### 5.1 Escritura durable

1. El cliente valida la acción completa y congela identidades y días civiles.
2. Cifra el snapshot y persiste localmente una intención durable.
3. API materializa estructura y binding dentro de la frontera transaccional correspondiente.
4. API registra metadata y emite una capacidad temporal ligada a propietario, objeto y reserva.
5. El cliente transfiere ciphertext mediante el canal autenticado del Vault y la API lo almacena en MySQL.
6. Cliente y API verifican tamaño, existencia e integridad según su responsabilidad.
7. Sólo después se confirma la revisión, se retira la sustituida y se comunica «Sincronizado».

Un retry reutiliza identidad, token, snapshot y operación. Un timeout ambiguo se reconcilia; no se finge descarte cuando API pudo aceptar.

### 5.2 Recovery y dispositivo único

Recovery pagina el inventario completo, descarga y descifra localmente, agrupa por identidad, selecciona una revisión inequívoca y publica sólo después de validar el conjunto. No ejecuta borrados remotos.

La beta usa un dispositivo activo por Vault. Recuperar en otro dispositivo sustituye al anterior; no existe sincronización continua ni resolución de conflictos entre dos dispositivos activos.

## 6. Borrado y retención

### 6.1 Experiencia, hito o período

- Una experiencia independiente puede eliminarse sin borrar su período.
- Iniciar el borrado desde una experiencia vinculada elimina conjuntamente experiencia e hito sólo si cumple `latest-only`.
- Eliminar sólo el último hito posterior conserva opcionalmente su experiencia como independiente; eliminar ambos retira también su binding y blobs.
- Un período posterior sólo puede eliminarse cuando su hito inicial es su único hito; se eliminan período, hito y todas sus experiencias.
- El período inicial sólo desaparece con el Crush.

La API resuelve todos los bindings afectados bajo la operación funcional y aplica retirada a sus blobs. El cliente limpia entradas locales después de confirmar. La purga física ocurre siete días después.

### 6.2 Crush y cuenta

Eliminar un Crush coordina perfil, períodos, hitos, experiencias, bindings, revisiones remotas, estado local y fotos.

La baja de cuenta tiene como objetivo retirar el acceso de inmediato y eliminar íntegramente cuenta, diario y Vault, con todas sus copias recuperables identificables, dentro de [RP-BAJ-017](../rules/DATA_LIFECYCLE.md#baja). No espera siete días ni conserva estructura seudonimizada para agregados. La adaptación de la implementación y la verificación operativa de todas las copias siguen pendientes; el detalle está en [Ciclo de vida](04_MDL_Ciclo_Vida_Retencion_Derechos.md).

### 6.3 Backups y restauraciones

La ventana de siete días del borrado individual no acredita el borrado de snapshots RDS, versiones S3, réplicas ni copias de proveedores. La baja exige eliminar también las copias recuperables identificables dentro de RP-BAJ-017; una copia nueva no sanea las anteriores. La existencia y configuración reales de esas copias no están verificadas. El procedimiento debe demostrar destrucción y evitar reactivar datos retirados al restaurar.

## 7. Almacenamiento por capa

| Capa | Contenido | Control principal | Riesgo |
|---|---|---|---|
| Memoria del cliente | plaintext y VMK durante sesión | bloqueo, ciclo de vida y aislamiento | dispositivo desbloqueado o instrumentación |
| Almacén seguro | VMK/material local | protección y namespace | acceso físico o supervivencia no deseada |
| SQLite local | ciphertext, metadata e intenciones | cifrado, namespace y file protection | backup, corrupción o restauración |
| API/RDS | cuenta, estructura, email cifrado, índice, encapsulaciones, bindings y metadata | auth, ownership, TLS, claves de backend y mínimo privilegio | inferencias, acceso interno y exposición de claves |
| API/MySQL | estructura, metadata y ciphertext | autenticación, propiedad, TLS, cifrado del cliente y backups controlados | copia, metadata, acceso interno y purga |
| Fotos locales | contenedores AES-256-GCM de imágenes saneadas; plaintext temporal en memoria desbloqueada | clave dedicada derivada de la VMK, sandbox, file protection, autenticación y exclusión de backup | dispositivo desbloqueado comprometido, memoria y borrado |
| Observabilidad | contexto técnico permitido | allowlist, scrubbing y acceso | fuga accidental de payload o identificadores |

## 8. Amenazas relevantes

| Amenaza | Consecuencia | Salvaguarda o respuesta |
|---|---|---|
| takeover sin secreto Vault | acceso a estructura y metadata | autenticación, revocación, rate limits y alertas |
| dispositivo desbloqueado comprometido | acceso temporal a plaintext y fotos ya descifradas | bloqueo, purga de memoria, almacenamiento cifrado y guía de dispositivo |
| secreto de recovery expuesto | descifrado del Vault afectado | educación, soporte sin secretos y respuesta diseñada |
| RDS o clave de cifrado backend expuestos | cuenta, email, estructura, inferencias y metadata | keyring, rotación, mínimo privilegio, segmentación y auditoría |
| MySQL/ciphertext expuesto | copia de contenido cifrado y patrones | mínimo privilegio, autenticación, AES-GCM y evaluación combinada |
| fallo de ownership | acceso cruzado | scoping, transacciones, tests y fallo cerrado |
| logs con payload | exposición de contenido o secretos | allowlist, scrubbing, tests y monitorización |
| restauración de backup | reaparición de datos retirados | inventario, restore controlado y repurga |
| dos dispositivos activos | conflicto o revisión perdida | sustitución explícita y restricción de beta |

## 9. Evidencia previa al lanzamiento

- versión exacta de clientes, API y migraciones;
- ausencia de campos privados en contratos y columnas funcionales;
- cifrado efectivo del email y protección del índice de búsqueda;
- pruebas de ownership, cuota, expiración, retry, recovery y borrados;
- evidencia de purga, versionado y backups;
- evidencia de que las fotos persisten sólo como contenedores autenticados, sin temporales o miniaturas en claro, además de exclusión de backup y borrado de fotos/almacén seguro/SQLite;
- configuración efectiva de TLS, MySQL, IAM, claves, observabilidad y logs;
- prueba de interoperabilidad del Vault en cada plataforma habilitada;
- revisión independiente proporcionada del diseño y la implementación criptográfica;
- evidencia de cumplimiento de `LEG-EIPD-001`, `LEG-TRN-001` y `LEG-DOC-001`.

## 10. Estado jurídico

El lenguaje sobre E2EE, recovery, retención, dispositivo, acceso, portabilidad y email recuperable se rige exclusivamente por `LEG-TRN-001`, `LEG-DER-001`, `LEG-RET-001` y `LEG-DOC-001` del [registro jurídico canónico](README.md#registro-jurídico-canónico).
