# 4. Ciclo de vida, conservación y ejercicio de derechos

> Modelo funcional objetivo de la beta a 15 de noviembre de 2026. El estado de plazos, excepciones y lenguaje público se mantiene exclusivamente en el [registro jurídico canónico](README.md#registro-jurídico-canónico) y se contrasta por separado con la configuración real.

## 1. Principios operativos

- conservar sólo datos necesarios para una finalidad aprobada;
- distinguir uso activo, borrado funcional, purga, backup y conservación jurídica;
- no presentar soft delete como destrucción física inmediata;
- no presentar seudonimización como anonimización;
- coordinar estructura, Vault, dispositivo y proveedores;
- no copiar contenido íntimo a tickets, emails, logs o expedientes de derechos;
- demostrar qué se eliminó, qué se retiene, por qué y hasta cuándo.

## 2. Ciclo de vida

1. **Alta:** email crea una cuenta provisional; Apple, sólo en iOS, puede crear una cuenta verificada sin contraseña MDL.
2. **Verificación:** la provisional sólo accede al flujo de email durante siete días; los reenvíos no amplían el plazo.
3. **Uso:** API conserva cuenta y estructura; el cliente cifra/descifra el Vault localmente.
4. **Rectificación:** una edición sustituye estructura y/o una revisión cifrada conforme a la frontera durable.
5. **Archivo:** oculta un Crush de la lista activa sin eliminar su historia.
6. **Borrado funcional:** retira la entidad del uso ordinario después de confirmación.
7. **Purga:** destruye filas u objetos elegibles tras su ventana técnica.
8. **Baja:** retira acceso y registra el borrado integral de cuenta, diario y referencias identificables según RP-BAJ-017..019; la implementación y su cumplimiento están pendientes de verificar.
9. **Backups:** las copias recuperables identificables de una cuenta dada de baja cumplen el mismo plazo integral; su retención general no lo amplía y restaurar no reactiva datos retirados.

## 3. Matriz vigente de conservación y evidencia

| Categoría | Regla vigente | Acción al borrar/baja | Evidencia operativa necesaria |
|---|---|---|---|
| Cuenta activa | mientras exista cuenta y finalidad | retirar acceso y eliminar toda la cuenta conforme a RP-BAJ-017 | implementación, plazo y verificación de copias |
| Cuenta provisional | siete días fijos desde alta | baja íntegra y liberación del email | scheduler y prueba de borrado |
| Email de cuenta | cifrado recuperable durante vida de cuenta | retirar email e índice | keyring, rotación, backups y evidencia |
| Sesión | siete días desde emisión | revocación inmediata en logout/baja | pruning efectivo |
| Identidad Apple | mientras exista vínculo | retirar y solicitar revocación al dar de baja | transparencia, Private Relay y evidencia; sólo iOS en beta |
| Continuación Apple | diez minutos o primer uso | purga tras uso o vencimiento | token público no persistido |
| Revocación Apple fallida | hasta éxito o el límite de borrado de cuenta de RP-BAJ-017 | intentos finitos sin prolongar la retención identificable | reconciliar implementación y obligación del proveedor |
| OTP | 15 minutos; cinco intentos; bloqueo 15 minutos | invalidación tras uso, intentos o expiración | pruning y anti-enumeración |
| Inactividad | 18 meses desde `last_login` o `email_verified_at`, más 20 días | baja con el mismo resultado que la voluntaria | scheduler, aviso, tratamiento de la falta de entrega y prueba del recorrido conforme a `LEG-INA-001` |
| Aceptaciones | vida de la cuenta | borrar registros y recibos vinculables dentro de RP-BAJ-017 | implementación; cualquier excepción exige autorización expresa, no se presume |
| Estructura activa del diario | mientras exista entidad/cuenta | eliminación íntegra al dar de baja la cuenta, sin conservación seudonimizada | evidencia de toda la estructura y asociaciones |
| Snapshot Vault vigente | mientras exista entidad privada | retirada coordinada | acceso, portabilidad y backups |
| Revisión sustituida | hasta confirmar sustituta | retiro después de confirmación | monitorización de huérfanos |
| Subida Vault incompleta | 24 horas desde creación | liberar cuota al vencer y limpiar objeto/metadata | ejecución y evidencia operativa |
| Blob retirado | siete días para borrado individual; la baja aplica antes RP-BAJ-017 | destrucción programada, incluidas revisiones pendientes | reintentos, versiones, réplicas y backups |
| Binding opaco | hasta destruir la última revisión asociada | eliminar al completar purga | idempotencia y evidencia |
| Fotos locales cifradas | mientras exista foto/Crush/cuenta | borrar contenedor y auxiliares en el dispositivo; retirar plaintext de memoria al bloquear | clave derivada de la VMK, autenticación, exclusión de backup y file protection |
| Activity/Audit/Auth/Security | máximos de RP-CON; la baja no permite superar RP-BAJ-017 para datos identificables | purga; cualquier hold exige autorización expresa | inventario de vínculos y capacidad efectiva de eliminación |
| Logs y proveedores | máximos de RP-CON; la baja aplica RP-BAJ-017 a información identificable | eliminación dentro del plazo integral | retención efectiva, capacidad de supresión, región y DPA |
| Backups RDS/S3 | configuración efectiva sin verificar; RP-CON-003 no amplía RP-BAJ-017 | eliminar todas las copias recuperables identificables dentro del plazo integral | versiones, réplicas, snapshots, registros de recuperación y prueba de restore |
| Lead de la web pública | email cifrado, índice exacto, idioma, estado y evidencia versionada de aceptación | hasta oposición; después, retirada del sistema activo y cancelación de avisos pendientes | sin IP, `user_agent`, newsletter ni lista de supresión paralela; backups según su ciclo general |
| Feedback general de beta | diagnóstico de producto con `context` y cinco campos técnicos cerrados | purga íntegra dentro de los 30 días posteriores al fin de la beta si no existe una política sustitutiva aprobada | durante la beta sólo accede el responsable del producto mediante consulta directa a RDS; no existe listado HTTP |
| Feedback y recibo de baja asociados a la baja de cuenta | sólo durante la gestión del borrado si son identificables | eliminación dentro de RP-BAJ-017 | adaptar confirmación y comprobar copias, acceso y plazo |
| Estructura post-baja | no se conserva una fuente seudonimizada de cuentas eliminadas | eliminación íntegra | función agregada futura separada sujeta a `LEG-FUT-001` |

Los máximos generales de feedback, eventos y proveedores no autorizan conservar datos identificables de una cuenta tras RP-BAJ-017. Los plazos de este expediente describen el objetivo funcional, no la configuración desplegada ni una conclusión jurídica.

Los plazos aprobados sólo se consideran cumplidos cuando su configuración, tareas, pruebas y textos públicos coinciden con este expediente. Un cambio material exige actualizar todas esas capas y, cuando corresponda, una nueva revisión jurídica.

El lanzamiento público queda bloqueado hasta sustituir el tratamiento provisional del feedback de beta por una política aprobada e implementada que defina finalidad, campos, roles y mecanismo de acceso, retención y purga, transparencia, ejercicio de derechos y destino de los registros de beta. La solución pública no hereda por defecto el acceso directo a RDS. Si esa política no existe al terminar la beta, los registros de feedback de beta se purgan íntegramente dentro de los 30 días siguientes.

## 4. Baja por inactividad

Producto define este comportamiento:

1. Los 18 meses se cuentan desde `last_login`; si no existe en una cuenta verificada, desde `email_verified_at`.
2. Si faltan ambas fechas, no se cierra automáticamente y se genera una anomalía técnica investigable.
3. El plazo de 20 días comienza cuando el proveedor acepta el aviso para entrega; no se registran aperturas ni clics.
4. Los fallos temporales se reintentan de forma finita.
5. Un fallo general del proveedor o de configuración no inicia la gracia.
6. Un rechazo definitivo de esa dirección, incluido hard bounce o Private Relay desactivado, inicia los 20 días desde el último intento tras agotar los reintentos.
7. Sólo un login correcto durante la gracia cancela el cierre.

La activación del cierre automático se rige por `LEG-INA-001`.

## 5. Borrado por alcance

### 5.1 Foto

La aplicación elimina del dispositivo el contenedor cifrado, cualquier cache o thumbnail cifrada y sus referencias locales. La fotografía saneada nunca se persiste en claro; cualquier representación descifrada se retira de memoria al bloquear el Vault o retirar la sesión.

### 5.2 Experiencia e hito

- Una experiencia independiente puede eliminarse sin límite de antigüedad y sin borrar su período.
- Una experiencia vinculada no se elimina sola: inicia el borrado conjunto con su hito y queda sujeta a `latest-only`.
- Desde un último hito posterior elegible se puede eliminar sólo el cambio, conservando su experiencia como independiente, o eliminar ambas partes.
- La experiencia inicial sólo desaparece con el Crush.
- Las revisiones Vault afectadas se retiran y se purgan después de siete días.

### 5.3 Período

- El período inicial sólo desaparece con el Crush.
- Sólo puede eliminarse el período posterior más reciente cuando su hito inicial es su único hito.
- Puede contener experiencias independientes posteriores: todas se eliminan con período, hito inicial y experiencia inicial del período.
- El período anterior permanece cerrado y nunca se reabre.

La restricción funcional `latest-only` no limita los derechos jurídicos; una solicitud de derechos utiliza un procedimiento distinto de los botones ordinarios.

### 5.4 Crush

El borrado abarca perfil, períodos, hitos, experiencias, actividades relacionadas, bindings, revisiones remotas, entradas/intenciones locales y `LocalMedia/{crushId}` o equivalente. Archivar no ejecuta estas acciones.

### 5.5 Cuenta

El objetivo de baja es irreversible: retira el acceso y registra una intención durable de eliminación íntegra de la cuenta, su diario, aceptaciones, registros vinculables, Vault y copias recuperables conforme a [RP-BAJ-017..019](../rules/DATA_LIFECYCLE.md#baja). No espera la ventana de siete días del borrado individual. Las solicitudes desde la app y la herramienta administrativa comparten proceso y aviso al email registrado; su aceptación no anuncia destrucción completada. Implementación, inventario de copias y cumplimiento efectivo del plazo están pendientes de verificar.

El cliente elimina almacén seguro, SQLite, pendientes, preferencias sensibles, contenedores cifrados de fotos y representaciones descifradas únicamente después de confirmar el resultado remoto. Perder la respuesta se resuelve mediante el secreto de confirmación de baja sin exponer email o ID de cuenta.

No existe reset independiente del Vault. Restaurar un backup no puede reactivar una cuenta ni su diario.

## 6. Estructura después de la baja

El objetivo de la beta elimina toda la estructura de las cuentas dadas de baja. No conserva datos seudonimizados ni contribuciones para agregados futuros. La retirada de identificadores directos, por sí sola, no prueba el borrado ni excluye la posibilidad de vinculación.

Una función agregada futura requiere una nueva definición de finalidad, base, población, campos, retención, acceso y salvaguardas conforme a RP-BAJ-015 y `LEG-FUT-001`. Su eventual desarrollo no autoriza conservar la fuente de cuentas eliminadas.

## 7. Derechos de la persona usuaria

El procedimiento deberá autenticar proporcionalmente, registrar alcance sin copiar contenido Vault, localizar cuenta/estructura/metadata/proveedores, distinguir lo legible por backend de lo descifrable sólo en el dispositivo y atender acceso, rectificación, restricción, oposición, supresión y portabilidad conforme al criterio aprobado.

Backend puede exportar cuenta y estructura, pero no plaintext Vault. Una exportación legible completa requeriría generación local validada, formato interoperable, protección del archivo y una advertencia de que fuera de la app ya no queda protegido por el Vault. No debe prometerse hasta estar implementada y validada.

## 8. Solicitudes de terceras personas

La acreditación, búsqueda y equilibrio de derechos de terceras personas se rigen por `LEG-TER-001`.

No se accede indiscriminadamente al Vault ni se solicita a la persona usuaria su secreto de recovery.

## 9. Holds, incidentes y proveedores

Cualquier excepción de conservación debe identificar autorización, finalidad, datos, responsable, revisión y vencimiento conforme a `LEG-RET-001`; los incidentes se rigen por `LEG-INC-001`.

## 10. Evidencia previa al lanzamiento

- pruebas de cifrado local, ausencia de copias persistentes en claro, purga de memoria y borrado de foto, experiencia, hito, período, Crush y cuenta;
- prueba de purga individual a siete días y de subidas incompletas a 24 horas, sin extender el plazo integral de baja;
- prueba del borrado integral diario, su aviso y la vía administrativa, con todas las copias recuperables identificables dentro de RP-BAJ-017;
- inventario de backups/versiones y restore sin reactivación;
- retención efectiva de eventos y observabilidad;
- configuración real de email, rebotes e inactividad;
- comprobación de ausencia de estructura post-baja y aprobación del lenguaje público; tratamiento agregado futuro sujeto a decisión separada;
- procedimiento probado para persona usuaria y tercera persona;
- exportación local validada o texto público que describa honestamente su ausencia;
- aprobación de plazos, excepciones y lenguaje público.
