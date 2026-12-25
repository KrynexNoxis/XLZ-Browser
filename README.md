<img src="src/inicio/xlz.png" alt="Logo de XLZ Browser" width="108">

# XLZ Browser

Quería seguir usando las extensiones de Chromium, mantener uBlock Origin completo y poder pasar mis favoritos de un PC a otro sin depender de una cuenta de Chrome. De ahí salió este navegador para Windows.

**[Descargar para Windows x64](https://github.com/KrynexNoxis/XLZ-Browser/releases/latest/download/Instalar.exe)** · [Sitio oficial](https://xlz-browser.pages.dev/) · [Novedades](https://github.com/KrynexNoxis/XLZ-Browser/releases) · [Guía de uso](GUIA.md)

> [!IMPORTANT]
> La descarga estable **0.13.4** usa Chromium 159.0.8154.58. Google publicó [correcciones de seguridad posteriores](#antes-de-usarlo-como-navegador-principal). La actualización del motor está en pruebas.

![Nueva pestaña con el reloj, la búsqueda de Google y los accesos directos sobre el fondo del Porsche](vista.jpg)

## En desarrollo · XLZ Browser 0.14.0

Compilé [XLZ-Chromium 159.0.8154.112 desde las fuentes](https://github.com/KrynexNoxis/XLZ-Chromium/actions/runs/50823524382) y probé el cambio de motor con perfiles temporales. Google y DuckDuckGo recuperaron sus pestañas, favoritos y cookies de prueba. También comprobé que uBlock Origin completo sigue bloqueando anuncios.

[Resultados de las pruebas](PRUEBAS.md)

## Lo primero que vas a ver

Al abrir una pestaña tienes el reloj, la fecha, el buscador y seis accesos directos. Dejé el fondo que uso en mi PC. Puedes cambiarlo por una foto tuya desde el engranaje, arriba a la derecha. Para editar un acceso, haz clic derecho sobre él. El menú de la izquierda abre las aplicaciones de Proton.

Si ocultas el fondo, el navegador evita preparar la imagen para mostrarla. Si editas los accesos en dos pestañas a la vez, el editor te avisa cuando cambia la lista para que no sobrescribas otro enlace.

**Google viene seleccionado de fábrica.** Si solo quieres hacer una búsqueda en otro sitio, pulsa el icono de la barra de la nueva pestaña. Si cambias a DuckDuckGo desde la configuración general, abrirás un perfil independiente. Tus favoritos siguen en el anterior y vuelven a aparecer al regresar a Google.

## Qué incluye

- **uBlock Origin completo.** Es la versión clásica de la extensión. Puedes desactivarla en el configurador.
- **Extensiones de Chrome Web Store.** En la ficha de cada extensión hay un botón azul para instalarla. Si eliges Bitwarden o Malwarebytes Browser Guard al configurar el navegador, se abrirá la ficha correspondiente para que revises los permisos.
- **Sincronización opcional.** Puedes usar una carpeta compartida, Nextcloud o Google Drive. Los favoritos se combinan y el historial de los demás equipos se consulta por separado. Las contraseñas, las cookies y las sesiones quedan fuera.
- **Ahorro de memoria.** XLZ puede agrupar pestañas del mismo sitio, evitar procesos de reserva y reducir las precargas. En Configuración puedes desactivar el ahorro adicional y gestionar por separado la suspensión de pestañas y sus excepciones.
- **Listas grandes.** XLZ adapta el código de las páginas internas de Chromium para buscar y seleccionar favoritos, actualizar descargas y mostrar más entradas del historial con menos copias de datos.

## Instalación y actualizaciones

Descarga `Instalar.exe`, ábrelo y elige **Guardar y abrir**. A partir de ahí usa el acceso **XLZ Browser**. Para volver al panel escribe `chrome://settings/#navegador` en la barra de direcciones.

Si vienes de **Navegador local**, elige **Reinstalar**. La aplicación ahora se llama XLZ Browser y usa el icono del ojo. Los perfiles siguen en la misma carpeta.

**Desde la 0.13.0, las actualizaciones son automáticas.** XLZ Browser consulta GitHub al abrirse y cada seis horas de uso. Si hay una versión estable nueva, descarga el instalador completo, comprueba su firma y espera a que cierres el navegador. Al volver a abrirlo intenta recuperar las pestañas de la sesión anterior. Puedes adelantar la comprobación con **Buscar actualizaciones**.

Desde la 0.13.4, cada perfil recupera sus propias pestañas la primera vez que lo abres después de actualizar. Puedes abrir Configuración primero. XLZ conserva los ajustes locales y deja el primer intercambio automático con otros equipos para el siguiente ciclo. Guarda el trabajo pendiente: las ventanas de incógnito se descartan y cada sitio decide cuándo caduca tu sesión.

Si tienes la 0.12.0 o una anterior, descarga una vez el instalador de arriba, cierra XLZ Browser y elige **Reinstalar**. Se conservan los perfiles. Puedes saltarte versiones intermedias.

El instalador no está firmado con un certificado de Windows. Descárgalo desde las publicaciones de este repositorio. Cada versión incluye la suma SHA-256 para comprobar el archivo.

![Información de XLZ Browser en modo oscuro](informacion.png)

## Antes de usarlo como navegador principal

La base es **Ungoogled Chromium 159.0.8154.58**. Elegí esa versión por la compatibilidad con Manifest V2. Mantener una versión antigua implica que pueden faltar correcciones de seguridad posteriores. Google Safe Browsing tampoco está disponible. Si vas a visitar sitios de riesgo, ten en cuenta estas limitaciones.

Puedes seguir las [compilaciones del motor desde las fuentes](https://github.com/KrynexNoxis/XLZ-Chromium/actions/workflows/build-x64.yml). Solo se distribuyen con XLZ después de revisar su compatibilidad y probar la actualización de perfiles.

**Aviso de seguridad (19 de diciembre de 2026).** Google publicó correcciones posteriores en [159.0.8154.107/.108](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_0515809033.html) y [159.0.8154.112/.113](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01147941507.html). La 0.13.4 mantiene el motor anterior. Para operaciones sensibles, utiliza un navegador que incluya los parches recientes.

Las búsquedas se envían al proveedor que elijas. Para comprobar versiones, el navegador consulta la API pública de GitHub. La sincronización viene desactivada. Si la activas, guarda la clave de vinculación fuera de la carpeta compartida: la necesitarás en el segundo equipo.

El lanzador y la sincronización están escritos en Rust. La nueva pestaña y el panel de ajustes van integrados en Chromium. El código propio de XLZ Browser es privado. Este repositorio distribuye los instaladores oficiales y su documentación. [Licencias y componentes de terceros](LICENCIAS.md).

[![Made with Slint](slint.png)](https://slint.dev/)
