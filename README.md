# GDMexico_AdminActionLog (module-action-log)

Registro de actividad (audit trail) del admin para Magento 2 Community Edition. Guarda quién hizo qué, cuándo y desde qué IP.
Compatible con Magento 2.4.2 a 2.4.9 (PHP >= 7.4).

## Qué registra

Una fila por acción del admin (mismo formato que el Action Log de Adobe Commerce): **Time, Action Group, Action, IP Address, User Name, Result, Full Action Name, Details y Full Details**.

- Guardados, eliminaciones, acciones masivas, exportaciones/importaciones, limpieza de caché, inicios y cierres de sesión (exitosos y fallidos). Opcionalmente también vistas y listados (*Log Views and Listings*, apagado por defecto por volumen).
- **Full Details** (enlace *View*): todos los modelos modificados por la acción, con valor anterior y nuevo por campo. Los cambios de Stores > Configuration se registran con la ruta y el scope.
- Valores sensibles (contraseñas, tokens, API keys, campos cifrados) se guardan enmascarados (`********`).
- **Result** es *Failure* si la acción muestra un mensaje de error o responde con código HTTP >= 400.

## Cómo funciona (proceso)
El módulo escucha eventos del área **adminhtml** (`etc/adminhtml/events.xml`), así que nada de esto corre en frontend, API, CLI ni cron. Cada petición del admin genera como máximo **una fila** en la tabla `gdm_admin_action_log`.

1. **Inicio de la petición** (`controller_action_predispatch` → `Observer/ControllerPredispatch`): toma el usuario de la sesión admin y lo guarda en `Model/RequestCollector` (un buffer compartido durante la petición). Se guarda al inicio porque en un logout la sesión ya no existe al terminar. También registra un `register_shutdown_function` como respaldo, por si el controlador termina con `exit`, una redirección o un error fatal y nunca llega al paso 3.
2. **Durante la petición** (`model_save_after` / `model_delete_after` → `Observer/ModelChange`): por cada modelo que se guarda o elimina, `Model/ChangeDetector` compara `getOrigData()` contra `getData()` y arma la lista de campos con valor anterior y nuevo:
   - Sin datos originales → `create`; con datos originales → `update`; evento de borrado → `delete`.
   - Solo considera campos escalares. Omite los campos de `ignoredFields` y los modelos de `ignoredClasses` (`etc/di.xml`).
   - Compara números como números (`10` = `10.0000`) y trata `null` y `''` como iguales, para no registrar cambios falsos.
   - Enmascara con `********` los campos cuyo nombre coincide con contraseña, token, API key, hash, etc.
   - Corta los valores a 1,000 caracteres y guarda hasta 200 entidades por petición.
   - Para Stores > Configuration (`Magento\Framework\App\Config\Value`) registra la ruta y el scope (`ruta [scope/id]`), y oculta el valor si el campo está cifrado.
   - Los cambios se acumulan en `RequestCollector`; todavía no se escribe nada.
3. **Fin de la petición** (`controller_action_postdispatch` → `Observer/ControllerPostdispatch` → `Model/RequestLogger::flush()`), o el respaldo de shutdown si no hubo postdispatch:
   - Sale sin registrar si el módulo está apagado, no hay usuario admin o la acción está en `ignoredActions` (login, bookmarks de grids, búsqueda global, notificaciones).
   - `Model/ActionResolver` convierte el *full action name* (p. ej. `catalog_product_save`) en la **acción** (`save`, `delete`, `mass_action`, `flush`, `export`, `import`, `login`, `logout`, `listing`, `view`) mediante expresiones regulares, y en el **grupo** (p. ej. *Products*) por el prefijo más largo configurado en `di.xml`.
   - Las vistas y listados sin cambios de datos solo se guardan si *Log Views and Listings* está activo.
   - **Result** = *Failure* si la respuesta tiene código HTTP >= 400 o hay mensajes de error en el admin; si no, *Success*.
   - **Details** toma los IDs de la petición (`id`, `product_id`, `section`, `selected[]`, etc.); si no hay, usa `Clase#id` de las primeras entidades modificadas.
   - `Model/Logger` inserta la fila directamente por SQL (no por modelo, para no disparar otra vez `model_save_after`). Agrega la IP con `RemoteAddress` y guarda las entidades como JSON en la columna `changes`. Una bandera evita escribir dos veces la misma petición.
4. **Inicio de sesión**: `backend_auth_user_login_success` y `backend_auth_user_login_failed` (`Observer/LoginSuccess`, `Observer/LoginFailed`) escriben su propia fila con acción `login` y resultado *Success* o *Failure*. En el intento fallido se guarda el usuario que se tecleó.
5. **Consulta**: System > Tools > Action Log (`Controller/Adminhtml/Log/Index` + `ui_component/gdm_actionlog_listing.xml`) muestra el grid con filtros y exportación. El enlace *View* (`Controller/Adminhtml/Log/View` + `templates/log/view.phtml`) abre el detalle con una tabla Campo / Valor anterior / Valor nuevo por entidad. Todo el contenido se escapa al mostrarse.
6. **Limpieza**: el cron `gdm_admin_action_log_cleanup` (`Cron/Cleanup`) borra en lotes de 10,000 los registros con `created_at` más antiguo que la retención configurada. La hora se guarda como expresión cron en `gdm_actionlog/general/cron_expr` al guardar *Cleanup Time* (`Model/Config/Backend/CleanupTime`). Con retención *Forever* no se borra nada.

Si cualquier paso del registro falla, el error se escribe en `var/log/system.log` (`GDMexico_AdminActionLog: ...`) y la operación del admin continúa normalmente.

### Tabla `gdm_admin_action_log`
| Columna | Contenido |
|---|---|
| `log_id` | ID autoincremental |
| `created_at` | Fecha y hora (UTC) |
| `user_id`, `username` | Usuario admin |
| `ip` | IP del cliente |
| `action_group` | Grupo (Products, CMS Pages, System Configuration…) |
| `action` | save, delete, mass_action, flush, export, import, login, logout, listing, view |
| `result` | success / failure |
| `request_action` | Full action name del controlador |
| `details` | IDs afectados (máx. 255 caracteres) |
| `changes` | JSON `{"entities":[{type,id,label,action,changes:{campo:{old,new}}}]}` |

Índices en `created_at`, `user_id` y `action`.

## Qué NO registra

- Cambios hechos fuera del área admin (CLI, cron, API REST, importaciones por consola).
- Escrituras directas por SQL que no pasan por modelos (p. ej. algunas acciones masivas de precio o importaciones CSV). Para productos, ver `LeanCommerce_ProductAudit`.
- Campos que no son escalares (arrays/objetos) ni los listados en `ignoredFields`.

## Consulta, exportación y permisos

- **System > Tools > Action Log**: filtros por fecha, usuario, IP, acción, entidad. Botón **Export** (CSV/XML) respeta los filtros aplicados.
- ACL: `GDMexico_AdminActionLog::actionlog` (ver el log) y `GDMexico_AdminActionLog::config` (configuración). Asignarlos solo a roles de confianza.
- El log es de solo lectura: no hay opción para editar o borrar registros desde el admin.

## Configuración y retención

**Stores > Configuration > GD México > Admin Action Log**

| Campo | Valores |
|---|---|
| Enable Action Log | Sí / No (default Sí) |
| Log Views and Listings | Sí / No (default No) |
| Keep Records For | 1 mes, 2 meses, 3 meses (default), 6 meses, 1 año, o siempre |
| Cleanup Time | Hora del día en que corre la limpieza (default 03:30) |

Un cron diario (`gdm_admin_action_log_cleanup`, a la hora configurada) borra en lotes de 10,000 los registros más antiguos que el periodo elegido. Requiere que el cron de Magento esté activo.

## Ajustes por sitio

Modelos y campos ignorados se definen en `etc/di.xml` (`ChangeDetector`: `ignoredClasses`, `ignoredFields`). Para ampliarlos en un sitio, sobrescribir el argumento desde un `di.xml` propio.

La IP se obtiene con `Magento\Framework\HTTP\PhpEnvironment\RemoteAddress`. Si el sitio está detrás de proxy/CDN, verificar en test que se registra la IP del cliente y no la del proxy; de lo contrario, indicar el header real (p. ej. `HTTP_X_FORWARDED_FOR`) en el argumento `alternativeHeaders` de `RemoteAddress` vía `di.xml`.

## Instalación

```bash
composer config repositories.action-log vcs git@github.com:Grupo-Dico/module-action-log.git
composer require gdmexico/module-action-log:^1.0
php bin/magento module:enable GDMexico_AdminActionLog
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy -f es_MX en_US
php bin/magento cache:flush
```

En el repo `dico` se declara igual que los demás módulos propios: entrada `vcs` en `repositories` y `require` en `composer.json`.

Compatibilidad: Magento 2.4.2 a 2.4.9, PHP 7.4 a 8.5 (el código evita sintaxis de PHP 8 para seguir funcionando en 7.4).

## Validación en test

1. Editar un producto, una página CMS y un valor de configuración; confirmar que aparecen con usuario, IP y valores anterior/nuevo.
2. Eliminar un bloque CMS de prueba; confirmar acción `delete`.
3. Iniciar sesión con contraseña incorrecta; confirmar `login_failed`.
4. Exportar a CSV con un filtro de fecha.
5. Cambiar retención a 1 mes, insertar un registro con `created_at` de hace 2 meses y otro de hace 10 días, y ejecutar el job de limpieza (ver *Pruebas de Desarrollo*); confirmar que solo se elimina el de hace 2 meses.
6. Medir el tiempo de guardado de un producto con y sin el módulo.

### Pruebas de Desarrollo (requieren SQL, CLI o cron)
`php bin/magento cron:run` solo ejecuta los jobs ya programados para esa hora. Para correr la limpieza en el momento:
```bash
php -r 'require "app/bootstrap.php"; $om = \Magento\Framework\App\Bootstrap::create(BP, $_SERVER)->getObjectManager(); $om->get(\Magento\Framework\App\State::class)->setAreaCode("crontab"); $om->get(\GDMexico\AdminActionLog\Cron\Cleanup::class)->execute(); echo "cleanup ok\n";'
```
- **Limpieza (1 mes)**: `config:set gdm_actionlog/general/retention_days 30`, insertar una fila con `created_at = NOW() - INTERVAL 60 DAY` y otra con `NOW() - INTERVAL 10 DAY`, correr la limpieza. Resultado: queda solo la de 10 días.
- **Retención Siempre**: `config:set gdm_actionlog/general/retention_days 0`, insertar una fila de 60 días, correr la limpieza. Resultado: la fila se conserva.
- **Fuera del admin**: anotar `MAX(log_id)`, cambiar un valor con `bin/magento config:set` y otro por API REST. Resultado: no hay filas nuevas con `log_id` mayor.
