# Política de privacidad de XLZ Browser

30 de diciembre de 2026 · Windows · Ediciones de Microsoft Store y GitHub

XLZ Browser es un navegador publicado por XenlyzKryz. Puedes navegar sin crear una cuenta de XLZ. El navegador no incluye un servicio propio de analítica publicitaria ni un servidor de XLZ para guardar tus perfiles.

## Datos en este equipo

Cada perfil guarda en Windows los ajustes, favoritos, historial, cookies, datos de los sitios, pestañas y permisos que necesita para navegar y recuperar la sesión. La nueva pestaña guarda localmente tus accesos y el fondo que elijas. El guardado de contraseñas en XLZ viene desactivado. Si lo activas, puedes consultar y borrar las contraseñas en el gestor del navegador. Desactivar la función no elimina los datos anteriores.

Puedes borrar datos desde **Configuración → Privacidad y seguridad** y gestionar los permisos de cada sitio. Los archivos descargados permanecen donde los guardaste. Las dos ediciones mantienen perfiles independientes. Restablecer o desinstalar la aplicación de Microsoft Store puede eliminar sus datos locales. Haz una copia de lo que necesites antes de hacerlo.

## Conexiones y terceros

- Los sitios y buscadores reciben las solicitudes que haces, incluida la dirección IP y, según el caso, la búsqueda, la URL, las cookies y la información que envías. Revisa sus políticas antes de compartir datos. Google y DuckDuckGo son las opciones de perfil. También puedes elegir otro proveedor para una consulta.
- Chromium y las extensiones pueden comunicarse con servicios externos. uBlock Origin consulta las fuentes de sus listas de filtros para actualizarlas. Si instalas complementos desde Chrome Web Store, Google procesa la solicitud y cada complemento puede acceder a datos según los permisos concedidos. Puedes gestionarlos en `chrome://extensions`. Google Safe Browsing no está disponible.
- En la edición de [Microsoft Store](https://privacy.microsoft.com/privacystatement), Microsoft administra la distribución y las actualizaciones. La edición de escritorio consulta [GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) para obtener las versiones y descargar actualizaciones. El [sitio de XLZ](https://xlz-browser.pages.dev/) se aloja en Cloudflare Pages. Al visitar estos servicios, sus operadores procesan información de conexión.

## Sincronización opcional

La sincronización viene desactivada. Si la habilitas, XLZ cifra los favoritos, las direcciones recientes del historial y determinadas preferencias antes de guardarlos en la carpeta, Nextcloud o Google Drive que elijas. Las direcciones pueden contener información sensible. El historial compartido se limita a 2.500 entradas recientes de hasta 90 días por perfil y equipo, sujeto a límites de tamaño. Las contraseñas guardadas, cookies y sesiones de navegación quedan fuera del intercambio.

La conexión directa al proveedor usa rclone. Google Drive solicita el alcance `drive.file` para trabajar con los archivos de la aplicación. Nextcloud usa la cuenta y la contraseña de aplicación que indiques. Windows protege la clave local de vinculación. Guarda una copia de esa clave en un lugar privado, separado de la carpeta de intercambio. Quien tenga la clave y los archivos puede leer su contenido. El proveedor puede observar datos como tamaños y fechas y aplicar sus propios plazos de conservación.

Puedes pausar o desvincular el equipo en **Configuración → XLZ Browser → Sincronización privada**. Una transferencia en curso podría terminar. Para retirar los datos compartidos, desvincula los equipos, revoca el acceso en el proveedor y elimina la carpeta `Navegador-Sync` y las copias que hayas guardado. Las copias en otros equipos y los elementos importados requieren limpieza por separado.

## Contacto y solicitudes

Para consultas, correcciones o solicitudes de privacidad, contacta con el editor mediante [soporte de XLZ Browser](https://github.com/KrynexNoxis/XLZ-Browser/issues). Las incidencias son públicas: no incluyas datos personales, contraseñas, claves, historial ni archivos del perfil. Para una consulta privada, pide un canal de contacto sin indicar el contenido de la solicitud. El editor no puede borrar a distancia los datos locales de tu equipo ni los de tu proveedor. Las solicitudes relativas a servicios externos se gestionan con sus respectivos operadores.
