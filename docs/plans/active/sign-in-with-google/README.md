# Acceso Google en Android

<a id="objetivo"></a><a id="alcance"></a><a id="interacción-entre-proyectos"></a><a id="orden-y-fases-transversales"></a><a id="estado-técnico-vigente"></a><a id="gates-de-distribución-y-legal"></a><a id="próximo-resultado-permitido"></a><a id="planes-locales"></a><a id="referencias"></a>

> **Estado:** AND-GOOGLE-01/02 y API-GOOGLE-01/02 aceptadas con evidencia automatizada. API-GOOGLE-03 y AND-GOOGLE-03 aceptadas como implementación con validaciones pendientes. La revisión Android confirma las guardas después de las lecturas suspendidas, el aislamiento por intento y el descarte al salir; su evidencia local es sintética y su regresión es parcial. La dependencia de implementación de AND-PAR-12 queda resuelta. Proveedor real, concurrencia MySQL, migraciones en el entorno de destino, regresión conjunta, dispositivo físico y distribución siguen pendientes. Las reglas funcionales viven en [Cuenta](../../../rules/ACCOUNT.md#google); los mecanismos técnicos, en los planes de [API](../../../../../api/docs/plans/active/sign-in-with-google/README.md) y [Android](../../../../../android/docs/plans/active/sign-in-with-google/README.md).

## Alcance

Crear, abrir y vincular el acceso Google a la misma cuenta, sesión y diario desde Android, conservando la acreditación explícita y la separación entre cuentas.

- [Reglas aprobadas, RP-GGL-001..022](../../../rules/ACCOUNT.md#google). Disponibilidad Android pendiente de implementación, validación y activación; no forma parte de la beta iOS/API.
- [Conservación de eventos y marcador de vínculo, RP-CON-006](../../../rules/DATA_LIFECYCLE.md#plazos).
- [Condición jurídica de activación](../../../legal/README.md#funciones-futuras) (`LEG-FUT-002`).

## Escenarios de aceptación

<a id="gwt-google-01--separación-por-plataforma"></a>
### GWT-GOOGLE-01 — Separación por plataforma

**Dado** el flujo no autenticado de Android
**Cuando** se habilita la función en una distribución Android futura
**Entonces** ofrece email/contraseña y Google, no Apple; iOS ofrece email/contraseña y Apple, no Google.

<a id="gwt-google-02--login-de-identidad-vinculada"></a>
### GWT-GOOGLE-02 — Login de identidad vinculada

**Dado** una identidad Google válida vinculada a un usuario activo
**Cuando** API valida token, audiencia, vigencia, nonce y replay
**Entonces** emite una sesión MDL para esa misma cuenta y Android abre su mismo Vault.

<a id="gwt-google-03--alta-nueva"></a>
### GWT-GOOGLE-03 — Alta nueva

**Dado** una identidad Google válida no vinculada con email acreditado
**Cuando** la persona declara una fecha que acredita mayoría de edad y acepta las versiones legales vigentes
**Entonces** se crean atómicamente la cuenta, la identidad Google y sus aceptaciones y se inicia sesión sin contraseña ni OTP MDL.

<a id="gwt-google-04--sin-merge-automático"></a>
### GWT-GOOGLE-04 — Sin merge automático

**Dado** que el email Google coincide con una cuenta MDL existente
**Cuando** todavía no se acreditó esa cuenta
**Entonces** no se vincula ni se emite sesión y se ofrece el recorrido explícito de vinculación.

<a id="gwt-google-05--vinculación-explícita"></a>
### GWT-GOOGLE-05 — Vinculación explícita

**Dado** una cuenta MDL existente y una identidad Google todavía libre
**Cuando** la persona acredita ambos accesos y confirma la vinculación
**Entonces** Google se añade a la misma cuenta sin cambiar email, identidad, Vault ni diario.

<a id="gwt-google-06--cancelación-y-fallo"></a>
### GWT-GOOGLE-06 — Cancelación y fallo

**Dado** el selector de Google abierto
**Cuando** la persona cancela o la credencial falla
**Entonces** Android permanece no autenticado, conserva el formulario y diferencia cancelación neutral de fallo reintentable sin crear estado durable.

<a id="gwt-google-07--credencial-inválida-o-replay"></a>
### GWT-GOOGLE-07 — Credencial inválida o replay

**Dado** un token con firma, emisor, audiencia, vigencia o nonce inválidos, o una continuación ya consumida
**Cuando** llega a API
**Entonces** se rechaza sin crear, vincular o emitir sesión y sin registrar credenciales.

<a id="gwt-google-08--aislamiento-de-cuenta"></a>
### GWT-GOOGLE-08 — Aislamiento de cuenta

**Dado** que el dispositivo cambia de una cuenta A a otra B mediante Google
**Cuando** Android activa la nueva sesión
**Entonces** publica autenticación sólo después de activar el Vault de B y no mezcla claves, entradas, pendientes ni fotos de A.

<a id="gwt-google-09--acceso-entre-plataformas"></a>
### GWT-GOOGLE-09 — Acceso entre plataformas

**Dado** una cuenta creada con Google
**Cuando** añade y verifica su primera contraseña MDL
**Entonces** puede acceder por email/contraseña desde iOS a la misma cuenta y Vault sin retirar Google.

<a id="gwt-google-10--revocación-o-indisponibilidad"></a>
### GWT-GOOGLE-10 — Revocación o indisponibilidad

**Dado** el ciclo de acceso Google definido en RP-GGL-017/018
**Cuando** MDL recibe una confirmación auténtica de revocación de Google
**Entonces** aplica RP-GGL-017 a la cuenta afectada en todas las plataformas, conservando los datos y los demás métodos; avisos repetidos o anteriores a una re-vinculación confirmada no invalidan accesos posteriores. Una indisponibilidad o una credencial inválida aislada no se interpreta como esa confirmación ni simula una sesión.

<a id="gwt-google-11--re-vinculación-tras-revocar"></a>
### GWT-GOOGLE-11 — Re-vinculación tras revocar

**Dado** un vínculo Google revocado y su cuenta MDL activa y verificada
**Cuando** la persona acredita de nuevo Google y el acceso a esa misma cuenta y confirma la vinculación conforme a RP-GGL-022
**Entonces** recupera el método Google conservando la cuenta y el diario; autorizar Google sin esa confirmación o acreditar otra cuenta MDL no reactiva ni transfiere el vínculo.

## Orden y estado

| Fase | Resultado | Estado |
|---|---|---|
| AND-GOOGLE-01 | Autorización nativa aislada. | Aceptada con evidencia automatizada. |
| API-GOOGLE-01 | Verificación y continuación de uso único. | Aceptada. |
| API-GOOGLE-02 | Login, alta, vínculo explícito y primera contraseña. | Aceptada con evidencia automatizada. |
| AND-GOOGLE-02 | Acceso público y vínculo desde sesión existente, sin adoptar otra cuenta. | Aceptada con evidencia automatizada; proveedor real pendiente. |
| API/AND-GOOGLE-03 | Revocación, baja, limpieza de credenciales y re-vinculación aprobada. | Implementación aceptada con validaciones pendientes en API y Android. Evidencia local sintética; regresión Android parcial. Proveedor real, concurrencia MySQL, instalación/integración física y distribución siguen pendientes; las pruebas de paridad mantienen 14/15. |
| GOOGLE-04 | Configuración, cumplimiento de `LEG-FUT-002`, validación física e integración. | Pendiente antes de distribución. |

## Planes locales y salida

- [API](../../../../../api/docs/plans/active/sign-in-with-google/README.md).
- [Android](../../../../../android/docs/plans/active/sign-in-with-google/README.md).

El acceso público permanece deshabilitado hasta completar sus condiciones. Cada fase mantiene su evidencia y límites en el proyecto responsable. El cierre conserva la validación conjunta y reconciliación documental.

API-GOOGLE-03 dispone de evidencia sintética reportada sobre SQLite y AND-GOOGLE-03 de pruebas JVM dirigidas y presentación ES/EN preparada. Coordinación revisa código, consumidores y pruebas sin reejecutar suites. Los mecanismos y límites están en los planes [API](../../../../../api/docs/plans/active/sign-in-with-google/README.md) y [Android](../../../../../android/docs/plans/active/sign-in-with-google/README.md). La conservación funcional está definida en [RP-CON-006](../../../rules/DATA_LIFECYCLE.md#plazos) y la distribución aplica `LEG-FUT-002`; proveedor real, migraciones en destino y concurrencia MySQL siguen pendientes. La regresión API reportada conserva `LeadTest`; Android excluye pruebas de paridad que no compilan y mantiene fallos ajenos a Google. No se acredita una regresión completa sin errores. Google conserva 04 pendiente de sus autorizaciones y gates. La paridad está en pausa hasta revisar la propuesta del diseñador; Google es el frente activo de coordinación. No se configuran credenciales reales, registra el receptor, despliega ni habilita públicamente Google por esta aceptación. La iniciativa continúa activa.

## Próximo resultado permitido

La primera contraseña desde Ajustes tiene una dependencia adicional en [security-pre-beta-api](../security-pre-beta-api/README.md). Su contrato y la adaptación del cliente Google se contrastan antes de aceptar ese recorrido con la regla vigente; la aceptación previa no acredita la nueva frontera. Esta dependencia no incorpora Android al corte de seguridad API/iOS ni autoriza por sí sola modificar su cliente.

La acreditación Google se rige por [RP-GGL-014](../../../rules/ACCOUNT.md#google-a-email): autorización interactiva nueva ligada al intento y a la sesión por API, sin exigir una nueva contraseña o biometría Google ni otra comprobación local de presencia. API-SEC-01 está aceptada como contrato documental y API-SEC-02 como implementación local del servidor con proveedor sintético. La adaptación Android debe adoptar el nonce del servidor, las rutas y la prueba descritos en el [plan API de seguridad](../../../../../api/docs/plans/active/security-pre-beta-api/README.md); permanece pendiente y requiere su fase local autorizada. El cliente actual recibe `422` sin la prueba requerida. Las aceptaciones previas de primera contraseña no acreditan este contrato.

La preparación de lectura está contrastada y no modifica la aceptación de implementación de 03. La recuperación e integración API espera a que termine backups, por decisión del usuario; no se toca la API ni se abre trabajo paralelo de Google. El alcance técnico preservado sigue en el [plan API](../../../../../api/docs/plans/active/sign-in-with-google/README.md). No se exige un commit como condición para validar.

El paso activo es la preparación manual de Google Auth Platform por el usuario: registro de la aplicación, audiencia de pruebas y clientes OAuth web y Android con las huellas de sus certificados. Puede prepararse sin modificar API o Android, probar cuentas contra MDL ni habilitar el botón público. No incluye registro del receptor RISC, credenciales de servicio, migraciones ni despliegue. Los valores reales se mantienen fuera del chat y del repositorio; los agentes no los solicitan ni inspeccionan. La conexión de esta configuración con los clientes y el servidor espera su alcance autorizado.

El cierre local exige completar la integración y las pruebas automatizadas/manuales locales, incluidos errores, concurrencia en MySQL local y borrados con datos descartables. Después se completa la validación local propia de Google en Android sin reanudar la paridad visual ni convertir todos sus tests pendientes en un corte previo. Las conexiones, credenciales, proveedor real, receptor registrado, dispositivo y entorno publicados mantienen pasos reproducibles en la [validación operativa pre-beta](../../../../../api/docs/OPERATIONS.md#10-validacion-operativa-pre-beta); no sustituyen las pruebas locales ni mantienen por sí solos abierta la feature. No hay cierre declarado mientras queden pruebas locales y reconciliación documental pendientes.

La clave de Maps es independiente del registro OAuth. Los cambios en aplicaciones y entornos reales, las migraciones sobre datos persistentes y el despliegue conservan sus autorizaciones. La activación pública mantiene RP-GGL-020 y `LEG-FUT-002`. La paridad permanece en pausa.
