# 5. Cierre de la auditoría jurídica y evidencia pre-beta

> La revisión jurídica, la PIA, los Términos y la Política de Privacidad de la beta están entregados. Este documento conserva el alcance revisado y la evidencia técnica que MDL debe comprobar antes de distribuir.

## 1. Alcance revisado

Legal revisó MDL para la beta y el lanzamiento inicial, ambos limitados a España, incluyendo:

- responsable, encargados, destinatarios, representante y DPO;
- aplicación del marco jurídico al alcance territorial definido para España;
- finalidades, bases y compatibilidad de usos;
- información a personas usuarias y terceras personas descritas;
- categorías especiales, inferencias y necesidad de EIPD;
- edad mínima y mecanismo proporcionado de comprobación;
- privacidad por diseño, necesidad y minimización;
- conservación, borrado, backups y estructura posterior a la baja;
- acceso, rectificación, oposición, restricción, supresión y portabilidad;
- proveedores, transferencias, subencargados y medidas contractuales;
- seguridad, incidentes y lenguaje público sobre cifrado;
- control jurídico de cualquier ampliación futura de datos o proveedores.

## 2. Hechos esenciales

1. MDL es un diario privado, no una red social, y no publica perfiles.
2. La persona usuaria registra información sobre terceras personas que normalmente no tienen cuenta ni contacto con MDL.
3. La cuenta guarda fecha completa de nacimiento y género/país opcionales; nombre y teléfono no forman parte del perfil.
4. El email se conserva cifrado pero recuperable por API para operaciones autorizadas, con un índice exacto no reversible; no pertenece al Vault E2EE.
5. Sign in with Apple se ofrece sólo en iOS. Android utiliza email y contraseña; una cuenta Apple puede establecer una contraseña y conservar el mismo `User` y Vault.
6. API conserva IDs, fechas, situaciones, períodos, hitos, motivos catalogados, match, satisfacción, ratings, país, rasgos, asociaciones y metadata necesaria.
7. El cliente cifra nombre, género, profesión, WhatsApp, redes y cumpleaños del Crush, además de lugar y descripción de experiencias.
8. Períodos e hitos no tienen payload Vault ni texto propio; el relato de cada cambio vive en la experiencia vinculada.
9. Cada hito tiene una experiencia obligatoria. Las operaciones de corrección y borrado relacional aplican `latest-only` y pueden borrar conjuntamente experiencia, hito y período según su elegibilidad.
10. Backend no recibe la VMK en claro y no dispone de una operación para descifrar el Vault.
11. Un blob es el snapshot completo de un Crush o Experience; las revisiones anteriores sólo coexisten hasta verificar la sustituta.
12. Las fotos se sanean y permanecen exclusivamente cifradas en el dispositivo; sólo se descifran temporalmente con el Vault desbloqueado, no tienen copia remota y deben excluirse de backups.
13. La purga individual de ciphertext está prevista a siete días y las subidas incompletas caducan a 24 horas. La baja de cuenta tiene el plazo integral de RP-BAJ-017, cuya implementación y verificación operativa siguen pendientes.
14. Recovery sustituye el dispositivo y no equivale a sincronización continua entre dos dispositivos activos.
15. Las estadísticas de beta son exclusivamente personales y no combinan cuentas.
16. El objetivo de baja elimina toda la estructura y las copias recuperables identificables; no conserva una fuente seudonimizada para agregados. Una función agregada futura requiere definición y revisión separadas.
17. La web pública recoge solicitudes de acceso con aceptación expresa y versionada de Términos y Política; el email se cifra, no se vincula a IP y sólo permite los avisos de beta y lanzamiento hasta la oposición.

## 3. Registro de actividades

| Actividad | Personas y datos | Finalidad técnica | Sistemas/destinatarios | Ámbito revisado |
|---|---|---|---|---|
| Cuenta y autenticación | usuario: email cifrado, nacimiento, perfil mínimo, credenciales, sesión e IP/eventos | alta, acceso y seguridad | clientes, API/RDS y email | base, edad, necesidad y conservación |
| Sign in with Apple | usuario: `sub`, email/Private Relay, estado y material técnico | alta/acceso iOS, vínculo y revocación | iOS, API/RDS y Apple | transferencias, transparencia y retención |
| Verificación/recuperación | email, OTP, intentos, bloqueo y entrega | control del email y recuperación | API/RDS y mailer | anti-enumeración, retención y mensajes |
| Diario estructural | usuario/terceros: IDs, fechas, situaciones, match, cierres, hitos, satisfacción, ratings, país y rasgos | reglas, Timeline y estadísticas personales | clientes y API/RDS | sensibilidad, minimización y terceros |
| Contenido Vault | usuario/terceros: perfil privado y textos de experiencia cifrados | diario, sync y recovery | clientes y API/MySQL con ciphertext | transparencia, derechos y custodia de secretos |
| Fotos locales cifradas | terceros: imágenes | galería privada | dispositivo; sin API ni copia remota | información, cifrado local, memoria, backup y borrado |
| Timeline/Home/mapa | eventos, asociaciones, país y fechas | visualización personal | API/clientes | granularidad y retención |
| Estadísticas personales | agregados e inferencias de la cuenta | reflexión personal | API/clientes | sensibilidad, explicabilidad y necesidad |
| Baja integral | cuenta, diario, aceptaciones y demás datos vinculables, incluidas copias recuperables | supresión completa según RP-BAJ-017 | API, cliente y proveedores según alcance | implementación, destrucción de copias y comprobación del plazo pendientes |
| Auditoría y seguridad | IDs, IP, user agent, rutas, eventos y trazas | diagnóstico, abuso e incidentes | API y observabilidad | acceso, plazo y transferencias |
| Email transaccional | email, mensaje, entrega y rebote | OTP, recuperación y avisos | API/proveedor email | base, contenido, retención y subencargados |
| Leads de la web pública | email cifrado, idioma, estado y evidencia de Términos/Política | gestionar la solicitud y los avisos únicos de beta y lanzamiento | web, API/RDS y proveedor email | criterio recibido: consentimiento, sin IP y conservación hasta oposición |

## 4. Riesgos y seguimiento vigente

| Riesgo | Criterio vigente | Seguimiento |
|---|---|---|
| Terceras personas sin relación directa | cubierto por `LEG-REL-001` y `LEG-TER-001`, sin búsqueda administrativa por identidad | mantener el modelo aprobado; un campo o uso nuevo exige revisión |
| Inferencias íntimas | el catálogo actual está cubierto por `LEG-REL-001` y por la EIPD definitiva | comprobar las medidas declaradas conforme a `LEG-EIPD-002` |
| Reidentificación tras baja | la baja elimina íntegramente cuenta, diario y copias recuperables identificables; no conserva estructura seudonimizada | completar y verificar RP-BAJ-017..019 y `LEG-BAJ-001` |
| Transparencia de E2EE y fotos locales | los textos aprobados distinguen estructura legible, Vault E2EE y fotografías locales cifradas sin copia remota | mantener la arquitectura comunicada y su evidencia técnica conforme a `LEG-TRN-001` |
| Email cifrado recuperable | API sólo lo descifra para las finalidades autorizadas de cuenta y comunicación | comprobar acceso, claves, rotación, logs y copias |
| Borrado y backups | el plazo integral alcanza todas las copias recuperables identificables | inventariar, probar supresión y restauración y conservar evidencia |
| Secretos de recuperación y dispositivo único | los textos finales explican custodia, pérdida, sustitución y ausencia de sincronización multidispositivo | validar los recorridos y ayudas publicados |
| Derechos y portabilidad del Vault | el procedimiento está cerrado sin crear una vía administrativa para descifrar el Vault | aplicar `LEG-DER-001` y el procedimiento aprobado |
| Inactividad con email no entregable | plazo, aviso y tratamiento del fallo de entrega están aprobados | comprobar el recorrido conforme a `LEG-INA-001` |
| Proveedores y transferencias | la revisión jurídica está cerrada para los proveedores y configuraciones comunicados | archivar DPA, región, subencargados y garantías conforme a `LEG-PRV-001` |

## 5. Autoridad del estado jurídico

El estado de aprobación y las condiciones de lanzamiento se mantienen exclusivamente en el [registro jurídico canónico](README.md#registro-jurídico-canónico). Esta guía conserva el alcance de la auditoría y la evidencia solicitada, pero no mantiene otra lista de preguntas ni otro estado de aprobación.

## 6. Entregables jurídicos recibidos

- política de privacidad y capas informativas;
- términos sobre diario de terceros, Vault, recovery, pérdida de secretos y baja;
- Registro de Actividades de Tratamiento definitivo;
- mapa de finalidades, bases, categorías, destinatarios y plazos;
- screening y EIPD definitiva;
- calendario de retención, matriz de backups y reglas de holds;
- procedimiento de derechos para persona usuaria y tercera persona;
- diseño jurídico de acceso y portabilidad del Vault;
- criterio jurídico sobre proveedores, subencargados, regiones y transferencias; la documentación contractual efectiva se conserva como evidencia operativa de `LEG-PRV-001`;
- política y plantillas de respuesta a incidentes;
- textos aprobados para baja, inactividad, borrado funcional y purga;
- criterio sobre la estructura posterior a la baja;
- disclosure de email cifrado y Sign in with Apple en iOS, incluido Private Relay y revocación;
- tratamiento de Android como distribución futura, fuera de la beta iOS/API.

## 7. Evidencia que ingeniería y operaciones deben aportar

- versión exacta de clientes y API;
- inventario de rutas y campos que demuestre ausencia de plaintext Vault;
- evidencia de cifrado del email y búsqueda protegida;
- pruebas saneadas de cifrado, ownership, cuotas, retry, recovery y borrados;
- cifrado local autenticado de fotos, ausencia de persistencia en claro, purga al bloquear y borrado integral de foto, experiencia, hito, período, Crush y cuenta;
- purga individual a siete días y limpieza de subidas a 24 horas; borrado integral de cuenta y copias identificables en el plazo de RP-BAJ-017;
- configuración de RDS, S3, versionado, lifecycle, backups y restauración;
- configuración de logs, observabilidad y proveedor de email;
- retenciones reales de eventos;
- personal con acceso, roles, MFA y trazabilidad;
- proveedores, regiones, DPA, subencargados y transferencias;
- prototipos de registro, consentimiento, recovery, borrado, baja e inactividad;
- prueba de que Apple y email acceden al mismo `User`/Vault sin duplicados y de que Android no crea una ruta paralela;
- simulación de derechos e incidentes.
- informe del pentest externo y cierre de los hallazgos que afecten a las medidas declaradas o a las condiciones de lanzamiento.

## 8. Criterios para textos públicos

La política y los términos deben distinguir:

- cuenta frente a diario;
- email cifrado recuperable frente a contenido Vault E2EE;
- contenido Vault frente a estructura y metadata legibles;
- persona usuaria frente a tercera persona;
- archivo, borrado funcional, purga y backup;
- recovery del Vault frente a recuperación de acceso;
- dispositivo único frente a sincronización multi-device;
- cifrado local de fotos frente a contenido E2EE y objetos remotos;
- estadísticas personales frente a un eventual tratamiento agregado futuro, sin conservar cuentas eliminadas como fuente.

No usar sin calificación profesional expresiones como «completamente anónimo», «nadie puede acceder», «borrado inmediato», «cero conocimiento» o «cumplimiento RGPD garantizado».

## 9. Referencias oficiales del expediente

- Reglamento (UE) 2016/679, [texto consolidado en EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=es).
- EDPB, [Guidelines sobre EIPD y alto riesgo](https://www.edpb.europa.eu/documents/guideline/data-protection-impact-assessments-high-risk-processing_en).
- EDPB, [Guidelines 4/2019 sobre protección de datos desde el diseño](https://www.edpb.europa.eu/documents/guideline/guidelines-42019-on-article-25-data-protection-by-design-and-default_en).
- AEPD, [realización de evaluaciones de impacto](https://www.aepd.es/derechos-y-deberes/cumple-tus-deberes/medidas-de-cumplimiento/realizacion-de-evaluaciones-de).
- Comisión Europea, [gestión de solicitudes de derechos](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/dealing-requests-individuals_en).
- Apple, [bajas y revocación de tokens](https://developer.apple.com/documentation/technotes/tn3194-handling-account-deletions-and-revoking-tokens-for-sign-in-with-apple).

Estas referencias orientan el encargo y deben contrastarse con la legislación y las autoridades competentes para el lanzamiento limitado a España.
