# SJB Turnstile

Cloudflare Turnstile en el login, el registro, la recuperación de contraseña y los comentarios de WordPress.

Versión actual: **1.0.1**

Autor: Daniel "Cancrexo" Prol · [cancrexo@gmail.com](mailto:cancrexo@gmail.com)

---

## Requisitos

- WordPress ≥ 6.0
- PHP ≥ 8.3
- Un widget de Turnstile en Cloudflare, con la site key y la secret key. Cómo crearlo: [Crear un widget en el panel de Cloudflare](https://developers.cloudflare.com/turnstile/get-started/widget-management/dashboard/).

---

## Instalación

1. Copia la carpeta del plugin en `wp-content/plugins/sjb-turnstile`.
2. En el escritorio de WordPress: **Plugins → Plugins instalados**.
3. Activa **SJB Turnstile**. Al activar se crea la tabla de intentos si todavía no existe.

---

## Configuración

Ruta: **Ajustes → SJB Turnstile**

Los formularios se guardan por AJAX, sin recargar la página. El resultado sale en un aviso abajo a la derecha.

| Pestaña | Qué hay |
|---------|---------|
| Cloudflare | Site key y secret key. Sin las dos, Turnstile no se aplica. **Probar** muestra el widget y comprueba las claves sin guardarlas. |
| Visualización | Un interruptor por formulario: login, registro, recuperar contraseña y comentarios. Salen encendidos. |
| Configuración | Registro de intentos, borrar la tabla al desinstalar, exportar y vaciar. |
| Extras | Bloquear el inicio de sesión por XML-RPC. Sale encendido. |
| Acerca de | Autor, versión y fecha. |

El modo del widget (Managed, invisible, etc.) se elige en el panel de Cloudflare, al crear el widget. El hostname de la página tiene que estar autorizado en ese widget.

### Formularios

| Formulario | Dónde aparece |
|------------|----------------|
| Login | `wp-login.php` y el shortcode de The7 `[dt_simple_login_form]` |
| Registro | Formulario de registro de WordPress |
| Recuperar contraseña | Formulario de contraseña perdida |
| Comentarios | Solo visitantes. Con sesión, pingbacks y trackbacks no pasan por Turnstile. |

Si un interruptor está apagado, esa pantalla no muestra el widget ni exige el token.

### Intentos

En **Configuración**, el interruptor **Registrar intentos** sale apagado. Encendido, cada comprobación guarda fecha y hora, IP, resultado (`ok` o `fail`) y página.

Una vez al día (WP-Cron) se borran los intentos de más de 90 días, aunque el registro esté apagado. La tarea programada se quita al desinstalar.

- **Exportar** descarga un JSON con todos los registros.
- **Vaciar registros** borra las filas y deja la tabla creada. Pide confirmación.
- **Borrar la tabla al desinstalar** sale apagado. Encendido, al desinstalar el plugin se elimina la tabla. Las claves y el resto de ajustes se borran siempre.

La lista de la pestaña muestra 20 intentos por página. Cambiar de página o de tamaño (20, 50 o 100) pide los datos por AJAX, sin recargar la pantalla, y muestra «Espera, por favor…». El JSON de exportar incluye todos.

### Extras

Con el interruptor encendido (sale encendido por defecto) se desactiva el inicio de sesión por XML-RPC (`xmlrpc.php`), porque ese camino no pasa por Turnstile. Los pingbacks siguen funcionando. Hay que apagarlo si el sitio usa Jetpack o la app móvil de WordPress. No depende de las claves, del interruptor del login ni de la constante de emergencia.

---

## Desactivar en caso de emergencia

Si Cloudflare no responde, la comprobación del token falla y nadie puede iniciar sesión, ni siquiera el administrador.

Para apagar Turnstile sin FTP ni desactivar el plugin, añade esta línea en `wp-config.php`, antes de «That's all, stop editing»:

```php
define( 'SJB_TURNSTILE_DISABLE', true );
```

Ningún formulario muestra ni exige Turnstile, y la pantalla de ajustes avisa de que está desactivado. La constante no afecta al bloqueo de XML-RPC, que se controla en Extras. Quita la línea cuando Cloudflare vuelva a responder.

---

## Licencia

GPL v2 o posterior.
