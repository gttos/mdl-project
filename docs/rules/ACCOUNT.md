# Reglas de producto — Cuenta de usuario

<a id="decisiones-pendientes"></a>

[Índice de reglas](../PRODUCT.md) · Alta y acceso, verificación, Apple, perfil de la cuenta de usuario, ajustes y recuperación de acceso.

<a id="requisitos"></a>
## Requisitos de la cuenta

- **RP-BASE-001.** MDL es un diario privado para personas de **18 años o más**. Quien cumple 18 hoy puede registrarse; quien todavía tiene 17, no. La regla aplica a todos los canales de alta.

<a id="inventario-cuenta"></a>
## Inventario funcional de la cuenta

- **RP-CUE-005.** La cuenta de la beta se compone del siguiente inventario cerrado.

Para este inventario, «legible por la API» significa que el servidor puede interpretar el valor y utilizarlo para las finalidades indicadas. No significa que cualquier persona pueda verlo. «Cifrado pero recuperable» significa que la base no conserva el valor legible, aunque la API puede descifrarlo para una operación autorizada. «No reversible» significa que el servidor puede comprobar el dato, pero no reconstruir su valor original. «Vault opaco» significa que el servidor sólo conserva ciphertext y no puede interpretar su contenido. «Transitorio o local» significa que el dato no se incorpora a la estructura durable legible de la API.

| Tratamiento | Dato exacto | Regla de la beta |
| --- | --- | --- |
| API legible | Identificador de la cuenta | Lo genera MDL, es inmutable y vincula los datos que pertenecen a la cuenta. |
| API legible | Fecha completa de nacimiento declarada | Es obligatoria, se conserva como fecha civil completa y permite demostrar qué fecha declaró la persona al darse de alta. La mayoría de edad se calcula desde esta fecha cuando corresponde validarla. |
| API legible | Género de la persona titular | Es opcional, pertenece al catálogo de género y puede añadirse, cambiarse o quitarse desde el perfil. |
| API legible | País de la persona titular | Es opcional, pertenece al catálogo de países y puede añadirse, cambiarse o quitarse desde el perfil. |
| API legible | Adjetivos de la persona titular | Selección opcional, única y sin «Me gusta»/«No me gusta», independiente de los Crushes, conforme a [RP-ADJ-001..013](CRUSH.md#adjetivos). |
| API legible | Estilo social de la persona titular | Selección opcional e independiente de los Crushes, conforme a [RP-ADJ-010](CRUSH.md#adjetivos). |
| API legible | Plan o nivel de acceso | Lo asigna el sistema. La persona no puede modificarlo desde el perfil. La beta se rige por RP-BASE-004. |
| API legible | Verificación del email | La ausencia de fecha identifica una cuenta por email todavía no verificada. Sólo el flujo de verificación puede fijarla. |
| API legible | Vencimiento de la cuenta provisional | Se fija desde el alta y no se prolonga por login, reenvíos ni nuevos códigos. |
| API legible | Fecha de alta | Deja constancia de cuándo se creó la cuenta y no es editable por la persona. Junto con `birth_date`, conserva la declaración utilizada para comprobar la mayoría de edad. |
| Administrado por el sistema | Última modificación de la cuenta | Registra una modificación durable de la cuenta. No sustituye la fecha funcional del cambio ni es editable desde el perfil. |
| API legible | Última autenticación correcta | Sólo cambia después de una autenticación correcta. Un intento fallido no la modifica. |
| API legible | Aviso de inactividad | Sólo registra el aviso que inicia el plazo de gracia previsto para la baja por inactividad. |
| API legible | Baja de la cuenta | Indica que la cuenta dejó de estar disponible. No es un campo editable del perfil ni sustituye las reglas completas de baja y borrado integral. |
| API legible | Tutoriales informativos completados | Sólo registran si cada tutorial correspondiente ya fue completado. No conceden ni retiran acceso a datos privados. |
| Cifrado pero recuperable por API | Email vigente | Es obligatorio y se conserva cifrado. La API puede recuperarlo únicamente para acceso, verificación, recuperación, cambio de email y comunicaciones autorizadas de la cuenta. |
| Derivado protegido | Índice exacto del email normalizado | Permite búsqueda y unicidad sin guardar otra copia legible. No se devuelve al cliente ni puede sustituir el cifrado de `email`. |
| No reversible | Verificador de contraseña MDL | Es opcional mientras un alta por email siga provisional y para una cuenta creada con Apple. Contiene únicamente un verificador no reversible, nunca la contraseña legible. |
| No reversible y temporal | Verificador candidato del alta | Cada iniciación válida conserva como máximo hasta su vencimiento el verificador de la contraseña propuesta, ligado a su capacidad y OTP. No permite login ni sustituye `password` hasta que ese mismo intento verifique correctamente. |
| Registros vinculados | Métodos Apple, capacidades/intentos de registro, sesiones, verificaciones, recuperaciones, cambios de email y aceptaciones legales | Sólo conservan los estados y evidencias exigidos por sus reglas. No amplían el perfil ni autorizan copias legibles adicionales del email. |
| Registros vinculados | Credencial de login biométrico | Identificador opaco, clave pública, estado y timestamps mínimos ligados a la cuenta y al dispositivo. Permite iniciar una sesión nueva sin conservar ni reproducir la contraseña; la clave privada permanece no exportable en el dispositivo y la credencial es revocable. |
| Transitorio | Contraseña legible, OTP introducido y credenciales temporales de Apple | Sólo existen durante la operación autorizada y no se incorporan al perfil ni a logs o diagnósticos. |
| Sólo dispositivo | Idioma de la aplicación | No forma parte de la identidad de la cuenta ni del Vault. Se conserva según RP-PER-003. |

- **RP-CUE-006.** El perfil personal de la cuenta está formado por `birth_date`, `gender_id`, `country_id`, `adjective_ids` y `social_style_id`. El email, la contraseña y los métodos de acceso se gestionan en sus flujos específicos; los estados del sistema se administran conforme al inventario anterior.
- **RP-CUE-007.** Crushes, relaciones, experiencias, fotos y contenido del Vault son entidades del diario vinculadas a la cuenta y conservan sus propios contratos.
- **RP-CUE-017.** Los ejemplos ficticios pertenecen exclusivamente a la demo local y conservan separadas las cuentas ordinarias y sus datos.

<a id="registro"></a>
## Registro e inicio de sesión

- **BR-3.01.** El registro por email exige exactamente: email, contraseña, fecha completa de nacimiento, aceptación de la versión vigente de los términos y aceptación de la versión vigente de privacidad. El registro con Apple se rige por [Acceso con Apple](#apple). El registro futuro con Google se define en [Acceso Google en Android](../FUNCIONES_FUTURAS_PARA_JIRA.md#google).
- **BR-3.02.** Todo registro exige aceptar explícitamente las versiones vigentes de términos y privacidad. Una versión ausente o desactualizada impide completar el alta.
- **BR-3.03.** El email identifica la cuenta sin distinguir mayúsculas y minúsculas.
- **BR-3.04.** La contraseña MDL tiene al menos ocho caracteres e incluye, como mínimo, una letra mayúscula, una letra minúscula, un dígito y uno de estos caracteres especiales: `@`, `$`, `!`, `%`, `*`, `#`, `?`, `&`. La aplicación informa esta misma lista de caracteres especiales.
- **BR-3.05.** La sesión vence **siete días desde la emisión del token**, sin renovación por actividad. Logout o revocación pueden terminarla antes.
- **RP-CUE-001.** El registro pide la fecha completa de nacimiento, también con Apple. MDL se basa en la fecha declarada por la persona y rechaza el alta si según esa fecha todavía no ha cumplido 18 años. Conserva la fecha civil completa en `birth_date` y la fecha del alta en `created_at` como constancia de la declaración realizada.
- **RP-CUE-002.** Un login fallido no modifica la cuenta, la última autenticación ni el plazo de cierre por inactividad.
- **RP-CUE-003.** Login y restauración resuelven el estado de acceso antes de mostrar datos privados. Una sesión inexistente, vencida o revocada no habilita el diario.
- **RP-CUE-004.** Logout retira acceso y contexto privado en memoria de esa sesión; no elimina cuenta ni Vault remoto.
- **RP-CUE-008.** La contraseña legible sólo existe mientras la persona la introduce para registrarse, entrar, cambiarla o recuperarla. MDL conserva únicamente un verificador no reversible de la contraseña. Ninguna pantalla devuelve ni muestra la contraseña existente.
- **RP-CUE-013.** El bloqueo local y el login biométrico son capacidades distintas. Face ID o Touch ID puede desbloquear el contenido local de una sesión vigente y, de forma separada, autorizar una credencial de login del dispositivo. El desbloqueo local no crea, renueva ni sustituye una sesión; la credencial de login no descifra el Vault ni reutiliza su VMK.
- **RP-CUE-014.** Activar el login biométrico exige una sesión MDL válida, volver a introducir correctamente la contraseña de acceso a MDL y superar la biometría local. La contraseña se usa sólo durante esa verificación y nunca se guarda en Keychain, UserDefaults, Vault, logs ni otra persistencia. El dispositivo genera una clave privada no exportable y protegida por el conjunto biométrico vigente; la API recibe únicamente su clave pública, un identificador opaco y la metadata técnica mínima de estado. Una cuenta sin contraseña MDL conserva App Lock, pero no activa este login hasta añadir una contraseña.
- **RP-CUE-015.** Iniciar sesión con biometría firma un desafío breve, impredecible y de un solo uso emitido por la API. Verificar la firma de una credencial activa crea una sesión MDL ordinaria con la misma vigencia y bootstrap que los demás métodos; no convierte la credencial biométrica en bearer, no transporta la contraseña y no permite reutilizar una firma o un desafío. La cancelación, un fallo biométrico o un error local no cierran otra sesión ni modifican la credencial anterior.
- **RP-CUE-016.** La beta admite como máximo una credencial de login biométrico activa por cuenta. El logout revoca la sesión actual pero conserva esa credencial cuando la persona la dejó habilitada, para que pueda volver a entrar con Face ID o Touch ID. Desactivarla, cambiar o recuperar la contraseña MDL, eliminar la cuenta, sustituir el dispositivo autorizado o invalidarse el conjunto biométrico revoca o inutiliza la credencial y retira su material local. Cambiar de cuenta nunca adopta ni sobrescribe silenciosamente la credencial de otra; una credencial revocada o desconocida exige un método de acceso normal.
- **RP-CUE-010.** Iniciar un alta por email no revela si la dirección está disponible, corresponde a una provisional o ya pertenece a una cuenta verificada. Todos los casos devuelven el mismo status, envelope, código, cuerpo, cabeceras y una capacidad opaca de registro con la misma forma y vigencia. Esa capacidad no es una sesión de cuenta, no autentica y no incluye identificadores observables. Una cuenta verificada recibe una capacidad señuelo sin estado durable, sin OTP y sin mutación; una dirección sin cuenta verificada crea o reutiliza sólo la provisional necesaria y un intento independiente al que se liga su OTP. El trabajo criptográfico y los límites públicos no omiten de forma observable ninguna rama.
- **RP-CUE-011.** Cada intento de alta por email liga de forma inseparable su capacidad opaca, OTP, verificador candidato, fecha de nacimiento declarada y versiones legales aceptadas. Presentar un OTP sin la capacidad correspondiente —o una capacidad con el OTP de otro intento— nunca completa el alta. Varios intentos sobre la misma provisional no se sobrescriben: sólo el par capacidad+OTP que gana bajo lock fija esos datos en la cuenta, invalida los demás intentos y emite la primera sesión. Así, recibir un código no activa una contraseña elegida por otra persona.
- **RP-CUE-012.** Una cuenta por email sin verificar conserva bloqueados acceso y vinculación con Apple. El intento devuelve el mismo rechazo público que una credencial inválida, sin sesión, vínculo, correo ni modificación. El registro continúa exclusivamente mediante su capacidad y operaciones de verificación.

<a id="verificacion-email"></a>
## Verificación obligatoria por email

- **BR-3.12.** Una iniciación de alta por email devuelve una capacidad opaca de registro, nunca una sesión autenticada. La capacidad sólo puede consultar el estado genérico del intento, reenviar dentro de sus límites, verificar o cancelarse; no autoriza login, Home, Settings, diario, perfil, vinculación federada ni configuración de Vault. La capacidad señuelo de una dirección ya verificada ofrece las mismas respuestas públicas sin tocar esa cuenta.
- **RP-VER-001.** Cada intento real envía automáticamente un OTP de seis dígitos ligado a su capacidad. Un fallo temporal de envío no convierte la cuenta en verificada ni impide reintentar dentro de ese mismo intento.
- **RP-VER-002.** El OTP dura 15 minutos, admite cinco intentos y bloqueo de 15 minutos dentro de su intento. Reenvío sustituye sólo el OTP de esa capacidad con cooldown progresivo; no invalida ni adopta los datos de otro intento.
- **BR-3.13.** La provisional y cada capacidad real vencen como máximo a los **siete días fijos desde la primera alta**. Login, nuevas iniciaciones, reenvíos y códigos nuevos no prolongan el deadline de la cuenta provisional.
- **BR-3.14.** Sin verificar no hay uso funcional desde UI ni API. Verificar correctamente capacidad y OTP del mismo intento completa atómicamente el alta con los datos de ese intento, invalida los demás y entrega la primera sesión sin exigir otro login.
- **RP-VER-003.** Una cuenta provisional por email no permite acceder a la aplicación, iniciar sesión ni añadir Apple hasta verificar su intento. El cliente conserva la capacidad de registro —separada de cualquier sesión de cuenta— al cerrarse y reabrirse para poder continuar o cancelar.
- **BR-3.15.** Vencidos siete días sin verificar se eliminan íntegramente la provisional, sus intentos, capacidades y OTP, se libera el email y no se conserva como lead ni destinatario comercial.
- **RP-VER-005.** Una cuenta creada con Apple no requiere un código de verificación de email de MDL cuando el proveedor acredita que el email está verificado.
- **RP-VER-006.** Durante la beta, los correos que transportan un OTP de MDL se envían en español, independientemente del idioma elegido en la aplicación. Localizarlos por preferencia de la cuenta o del dispositivo queda fuera del alcance de la beta y no se infiere desde locale, IP ni contenido de la cuenta.
- **RP-VER-007.** La verificación del registro informa de la solicitud de correo y permite introducir el código, verificar, reenviar o cancelar. La dirección se utiliza sólo mientras está disponible en memoria; al retomar sin ella se informa de forma genérica. La respuesta conserva la indistinguibilidad entre resultados públicos, sin confirmar disponibilidad de la dirección ni entrega del correo.

<a id="apple"></a>
## Acceso con Apple

- **RP-APL-001.** «Continuar con Apple» permite crear una cuenta MDL o entrar en una cuenta existente vinculada a Apple.
- **RP-APL-002.** El acceso con Apple exige que la persona autorice a MDL mediante su cuenta Apple.
- **RP-APL-003.** Una cuenta Apple sólo puede estar vinculada a una cuenta MDL. Una cuenta MDL sólo puede tener una cuenta Apple vinculada.
- **RP-APL-004.** Si la autorización con Apple falla, no se crea una cuenta, no se añade Apple como método de acceso y no se inicia sesión.

### Crear una cuenta con Apple

- **RP-APL-005.** El alta con Apple exige declarar la fecha completa de nacimiento, tener al menos 18 años y aceptar los términos y la política de privacidad vigentes. La fecha declarada se conserva conforme a RP-CUE-001. No exige crear una contraseña MDL.
- **RP-APL-006.** El alta utiliza el email verificado que entrega Apple, sin pedir que la persona lo escriba. Si elige compartirlo, se guarda la dirección personal seleccionada; si elige ocultarlo, se guarda la dirección intermediaria de Apple.
- **RP-APL-008.** Crear una cuenta o iniciar sesión con Apple requiere que Apple proporcione un email válido. Un email escrito manualmente no sustituye ese requisito.
- **RP-APL-009.** MDL no solicita ni guarda el nombre proporcionado por Apple.
- **RP-APL-010.** Después de autorizar Apple, la persona dispone de diez minutos para completar el alta. Vencido ese plazo, debe autorizar Apple de nuevo. La autorización sólo permite completar un alta.
- **RP-APL-011.** El alta se completa cuando quedan confirmados la cuenta, el acceso con Apple, las aceptaciones legales y el inicio de sesión. Si falla alguna parte, no queda una cuenta creada parcialmente.
- **RP-APL-012.** Cancelar el acceso con Apple conserva los datos introducidos en el formulario y no crea una cuenta, una vinculación ni una sesión. La cancelación no se presenta como un error.
- **RP-APL-014.** Antes de confirmar el alta, la aplicación informa que utilizará el email entregado por Apple.
- **RP-APL-024.** El correo intermediario de Apple se admite para la recuperación de acceso y los avisos de la cuenta. No se exige sustituirlo por un correo personal.

<a id="metodos-acceso-apple"></a>
### Añadir otro método de acceso

- **RP-APL-017.** Una misma cuenta MDL puede utilizar Apple y email con contraseña. Añadir un método de acceso conserva la cuenta y todos sus datos.
- **RP-APL-018.** Vincular Apple exige acreditar el acceso a la cuenta MDL y a la cuenta Apple, y confirmar expresamente la vinculación. La coincidencia de emails no vincula ni fusiona cuentas automáticamente.

<a id="apple-a-email"></a>
### Añadir email y contraseña a una cuenta creada con Apple

- **RP-APL-015.** Una cuenta creada con Apple que todavía no tenga contraseña puede añadir el acceso mediante email y contraseña desde los ajustes de una sesión MDL válida. La sesión acredita la cuenta actual y no se exige volver a autorizar Apple. Si no dispone de una sesión válida, puede establecer la primera contraseña mediante la recuperación enviada al email vigente y verificado, pero ese flujo de recuperación no permite cambiar el email.
- **RP-APL-016.** Al añadir este acceso, la persona puede conservar el email recibido de Apple o elegir otro. MDL envía siempre un código al email elegido y exige confirmarlo, incluso cuando se conserva exactamente la dirección personal o intermediaria recibida de Apple.
- **RP-APL-026.** Cambiar o verificar el email mediante el flujo general de cambio de email no crea una contraseña. Añadir el acceso mediante email y contraseña es una acción distinta que debe confirmarse expresamente.
- **RP-APL-032.** Después de verificar el email elegido y aceptar una contraseña que cumpla BR-3.04, MDL habilita atómicamente ambos datos como método de acceso de la misma cuenta. La operación conserva Apple, el identificador de la cuenta, el Vault y el diario; si falla cualquier parte, no deja cambiado el email ni creada la contraseña. Al completarse, se cierran todas las sesiones conforme a RP-OTP-007.

<a id="email-a-apple"></a>
### Vincular Apple a una cuenta MDL existente

- **RP-APL-027.** Si Apple comparte el mismo email que una cuenta MDL existente, la aplicación ofrece vincular Apple a esa cuenta. La coincidencia no concede acceso por sí sola.
- **RP-APL-028.** Si Apple entrega un correo intermediario o diferente, la aplicación ofrece «Ya tengo una cuenta MDL» para identificar la cuenta existente y vincularla.
- **RP-APL-029.** La vinculación desde «Continuar con Apple» requiere autorizar Apple, acreditar el acceso a la cuenta MDL con su email y contraseña y confirmar la vinculación. Si la persona no recuerda su contraseña, debe recuperarla antes de completar la vinculación.
- **RP-APL-030.** La vinculación también puede iniciarse desde los ajustes de una sesión MDL abierta. La persona autoriza Apple y confirma que quiere añadirlo a esa cuenta.
- **RP-APL-031.** Vincular Apple conserva el email MDL y su estado de verificación, pero sólo puede hacerlo una cuenta MDL ya verificada. La vinculación desde «Continuar con Apple» mediante email y contraseña responde rechazo de credenciales para una provisional igual que para credenciales inválidas; la vinculación desde ajustes exige una sesión de cuenta válida y verificada. Ninguna ruta federada convierte una capacidad de registro en sesión ni completa el alta por email.
- **RP-APL-033.** Si la identidad Apple ya está vinculada a otra cuenta MDL, la vinculación se rechaza completa y ninguna de las dos cuentas cambia. MDL no fusiona, absorbe ni transfiere automáticamente cuentas, aunque alguna parezca vacía. La persona debe utilizar la cuenta que ya tiene Apple o eliminar la que no quiera conservar; Apple sólo puede añadirse a otra cuenta después de que el servidor confirme que la identidad ha quedado disponible.

### Pérdida de autorización o indisponibilidad de Apple

- **RP-APL-020.** Si se revoca la autorización de Apple o deja de ser válida, se impide el acceso con Apple y se cierran las sesiones MDL afectadas. La cuenta y sus datos se conservan.
- **RP-APL-023.** Si el acceso con Apple no está disponible, la aplicación informa del problema y permite reintentar cuando se restablezca. No comunica que se ha iniciado sesión si el acceso ha fallado.
- **RP-APL-034.** El acceso con Apple está disponible en iOS durante la beta iOS/API. Una cuenta creada con Apple puede establecer su primera contraseña mediante el email vigente y verificado conforme a RP-APL-015.

<a id="perfil-cuenta"></a>
## Perfil de la cuenta de usuario y ajustes

- **RP-PER-001.** La edición del perfil muestra los datos actuales. Guardar conserva los campos que la persona no haya modificado; borrar un dato requiere que lo elimine expresamente.
- **RP-PER-002.** El perfil muestra la fecha completa de nacimiento declarada, sin presentar una edad exacta calculada. Para corregirla, la persona declara una nueva fecha completa; MDL vuelve a comprobar que tenga al menos 18 años y, si la corrección es válida, sustituye `birth_date` sin alterar `created_at`.
- **RP-PER-003.** La beta permite elegir español o inglés. Cambiar de idioma actualiza la aplicación y conserva la elección al cerrarla y volver a abrirla.
- **RP-PER-004.** Editar los datos del perfil no cambia el email, la contraseña ni los permisos de la cuenta.
- **RP-PER-007.** El perfil de la cuenta incluye género y país. Ambos se conservan mediante sus IDs de catálogo en la base de datos de la API, fuera del Vault.
- **RP-PER-008.** La información personal que MDL solicita y conserva para el perfil de la cuenta es la fecha completa de nacimiento y, cuando la persona los informa, género, país, adjetivos de personalidad y estilo social conforme a [RP-ADJ-001..013](CRUSH.md#adjetivos).
- **RP-PER-009.** Los únicos campos personales editables desde el perfil de la cuenta son `birth_date`, `gender_id`, `country_id`, `adjective_ids` y `social_style_id`. Género, país, adjetivos y estilo social son opcionales; la fecha de nacimiento es obligatoria y sólo se corrige conforme a RP-PER-002. Vaciar la selección de adjetivos utiliza `[]` conforme a RP-ADJ-002; retirar el estilo social utiliza `null` conforme a RP-ADJ-010. El email se muestra y cambia únicamente mediante [Cambio de email](#cambio-email); la contraseña se gestiona únicamente mediante su flujo específico; el idioma es una preferencia de la aplicación.
- **RP-PER-010.** La lectura del perfil presenta `birthDate`, `genderId`, `countryId`, `adjectiveIds` y `socialStyleId` como sus campos personales. Las dos selecciones están siempre presentes conforme a RP-ADJ-005. Los estados de verificación, acceso o plan se presentan únicamente en las superficies que los necesitan y permanecen administrados por el sistema.

<a id="datos-cuenta"></a>
## Protección del email de la cuenta

- **RP-VLT-005.** El email de la cuenta se conserva cifrado en el servidor, fuera del Vault. MDL puede utilizarlo para el acceso, la verificación, la recuperación y las comunicaciones de la cuenta. Esta protección también se aplica al email pendiente de verificación o cambio y al recibido de Apple.
- **RP-CUE-009.** Las copias de email sujetas a RP-VLT-005 son exactamente: el email vigente de la cuenta; el email de una cuenta provisional; la nueva dirección pendiente de un cambio; la dirección asociada a códigos de verificación o recuperación; y el email acreditado recibido de Apple. Colas, reintentos y envíos pueden transportarlo sólo durante la operación autorizada, sin dejar una copia durable legible ni incluirlo en logs, diagnósticos o mensajes internos de error.

<a id="cambio-email"></a>
## Cambio de email

- **RP-MAIL-001.** Para cambiar el email de la cuenta, el email actual debe estar verificado.
- **RP-MAIL-002.** La persona verifica la nueva dirección con un código enviado a ese correo. La dirección anterior permanece activa hasta completar la verificación.
- **RP-MAIL-003.** Al confirmar el código, la nueva dirección pasa a ser el email verificado de la cuenta. Si la verificación falla, se conserva la dirección anterior.
- **RP-MAIL-004.** Cambiar el email de MDL conserva los accesos Apple vinculados.
- **RP-MAIL-005.** Si la nueva dirección ya pertenece a otra cuenta MDL, el cambio se rechaza completo y ninguna de las dos cuentas cambia. MDL no fusiona, absorbe ni transfiere automáticamente cuentas, aunque alguna parezca vacía. La persona debe utilizar la cuenta que ya tiene ese email o eliminar la que no quiera conservar; el email sólo puede añadirse a otra cuenta después de que el servidor confirme que ha quedado disponible.
- **RP-MAIL-006.** Solicitar un cambio de email devuelve la misma respuesta pública cuando la dirección destino está disponible o ya pertenece a otra cuenta. Sólo una dirección disponible crea el cambio pendiente y recibe el OTP; una dirección ocupada no recibe código y no modifica ninguna cuenta. Sin un OTP válido, los pasos posteriores tampoco revelan cuál de esas ramas ocurrió. Esta indistinguibilidad no altera RP-MAIL-005: la confirmación sigue comprobando la unicidad bajo la frontera atómica y nunca fusiona ni transfiere cuentas.

<a id="contrasena-acceso"></a>
## Cambio de la contraseña de acceso

- **RP-PWD-001.** Una cuenta que ya tenga contraseña MDL puede cambiarla desde los ajustes de una sesión válida. La persona introduce la contraseña actual, la nueva contraseña y su confirmación; la nueva contraseña debe cumplir BR-3.04.
- **RP-PWD-002.** Una contraseña actual incorrecta, una confirmación distinta o una nueva contraseña inválida rechazan la operación completa sin modificar la cuenta, la contraseña ni las sesiones.
- **RP-PWD-003.** Un cambio correcto sustituye únicamente el verificador no reversible de la contraseña. Conserva el email y su verificación, los accesos Apple, el identificador de la cuenta, el Vault y el diario; después cierra todas las sesiones conforme a RP-OTP-007.
- **RP-PWD-004.** Una cuenta creada con Apple que todavía carece de contraseña añade su primer acceso mediante email y contraseña conforme a RP-APL-015/016/026/032.

<a id="recuperacion-acceso"></a>
## Recuperación de la contraseña de acceso

- **BR-3.06.** La recuperación utiliza un código de seis dígitos enviado al email de la cuenta. La aplicación muestra la misma respuesta al solicitarlo, exista o no una cuenta con esa dirección; sólo envía el código si la cuenta existe.
- **RP-OTP-001.** El código de recuperación vence a los 15 minutos y sólo puede utilizarse una vez.
- **BR-3.07.** La espera necesaria para reenviar el código aumenta en tres escalones.
- **BR-3.08.** Se admiten como máximo cinco intentos fallidos sobre un mismo código de recuperación, compartidos por su verificación y por la revalidación que confirma el reset. Verificar correctamente no reinicia ese presupuesto. Alcanzado el límite, el código queda bloqueado durante 15 minutos y tampoco puede completar el reset aunque después se presente correctamente.
- **BR-3.16.** Un código incorrecto, vencido o bloqueado muestra el mismo mensaje de error.
- **RP-OTP-005.** Recuperar la contraseña de acceso a MDL no recupera ni reinicia el Vault. La contraseña de acceso y los medios de recuperación del Vault son independientes.
- **RP-OTP-007.** Al establecer por primera vez, cambiar o recuperar la contraseña de acceso a MDL, se cierran todas las sesiones activas de esa cuenta, incluida la sesión actual. La persona debe volver a iniciar sesión.

<a id="bloqueo-local"></a>
## Bloqueo local de la aplicación

- **RP-LOCK-001.** El bloqueo local protege todas las pantallas privadas al volver a la aplicación desde segundo plano, incluidas las que estuvieran abiertas sobre otra pantalla.
- **RP-LOCK-002.** El bloqueo local no cierra ni prolonga la sesión. Una sesión vencida exige iniciar sesión de nuevo; desbloquear la aplicación no la reactiva ni recupera el Vault.

<a id="google"></a>
## Referencia a Google

El acceso Google y sus condiciones para Android se definen en [Funciones futuras aprobadas](../FUNCIONES_FUTURAS_PARA_JIRA.md#google). Su ejecución se coordina en [el plan de Google](../plans/active/sign-in-with-google/README.md).
