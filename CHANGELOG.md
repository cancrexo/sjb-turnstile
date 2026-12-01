# Changelog

Los cambios notables de SJB Turnstile. La versión del plugin es la de la cabecera (`1.0.1`).

## Sin publicar

- Los intentos de más de 90 días se borran solos una vez al día.
- Pestaña Extras con un interruptor, encendido por defecto, que bloquea el inicio de sesión por XML-RPC.

## 1.0.1 — 2026-11-30

- Corregido: el envío del enlace de restablecimiento de contraseña desde **Usuarios** (enlace individual y acción en lote) ya no lo bloquea Turnstile. Las peticiones con sesión iniciada no pasan por la verificación.
- La secret key se muestra oculta (campo de contraseña) y el navegador no la autorrellena.
- La constante **SJB_TURNSTILE_DISABLE** en wp-config.php desactiva Turnstile en todos los formularios, para emergencias.
- La tabla de intentos se pagina de 20 en 20 por AJAX, sin recargar la pantalla, con aviso de espera, números, anterior, siguiente y selector de 20, 50 o 100.
- Pestañas: Visualización (dónde se muestra el widget) y Configuración (intentos). La antigua Info abre Configuración.
- Botón **Probar** en Cloudflare: muestra el widget y comprueba las claves sin guardarlas.

## 1.0.0 — 2026-10-20

- Turnstile en el login, el registro, la recuperación de contraseña y los comentarios de visitantes.
- Pantalla en **Ajustes → SJB Turnstile**: Cloudflare, Configuración, Info y Acerca de.
- Guardado por una sola rutina AJAX, con aviso de éxito, aviso o error.
- Interruptores para activar cada formulario. Salen encendidos.
- Tabla de intentos (fecha y hora, IP, resultado y página), apagada hasta que se enciende el registro.
- Exportar los intentos a JSON y vaciar la tabla.
- Opción de borrar la tabla al desinstalar. Por defecto se conserva.
- El widget se escala al ancho del formulario.
- Botones con Dashicon y esquinas redondeadas.
