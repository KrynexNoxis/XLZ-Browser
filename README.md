<img src="src/inicio/xlz.png" alt="Logo de XLZ Browser" width="108">

# XLZ Browser

Quería seguir usando las extensiones de Chromium, mantener uBlock Origin completo y poder pasar mis favoritos de un PC a otro sin depender de una cuenta de Chrome. De ahí salió este navegador para Windows.

**[Descargar XLZ Browser 0.14.4 para Windows x64](https://github.com/KrynexNoxis/XLZ-Browser/releases/download/v0.14.4/Instalar.exe)** · [Sitio oficial](https://xlz-browser.pages.dev/) · [Guía de uso](GUIA.md)

> [!IMPORTANT]
> **Si ya usas XLZ Browser**, abre Configuración → XLZ Browser → Buscar actualizaciones. [Novedades y firma](https://github.com/KrynexNoxis/XLZ-Browser/releases/tag/v0.14.4) · [Suma SHA-256](https://github.com/KrynexNoxis/XLZ-Browser/releases/download/v0.14.4/SHA256SUMS.txt)

![Nueva pestaña con el reloj, la búsqueda de Google y los accesos directos sobre el fondo del Porsche](vista.jpg)

## Novedades de XLZ Browser 0.14.4

- **Nueva pestaña.** XLZ muestra el fondo compacto mientras prepara la foto 4K. En la prueba a 2560 × 1440, el tiempo hasta comprobar que la foto estaba lista bajó de 206 a 109 ms.
- **uBlock Origin completo.** Al preparar las 12 listas incluidas, el índice se copió 32 veces frente a las 119 de la versión anterior. Se mantuvieron las reglas y el bloqueo de la petición de prueba.
- **Sincronización.** XLZ sigue verificando las copias cifradas de tus otros equipos y evita importar otra vez los favoritos cuando los datos coinciden.

Se conservan el asistente clásico y los perfiles independientes de Google y DuckDuckGo. Consulta [cómo se hicieron las pruebas](PRUEBAS.md) y qué datos se recuperaron al actualizar.

### Mejoras de la 0.14.3

Vuelve el asistente clásico. Elige Google o DuckDuckGo y activa las extensiones y el ahorro de memoria con los interruptores. **Esc** o **×** cierran la ventana sin guardar los cambios. Si usas la actualización automática, puedes ver el asistente desde **Inicio → Configurar XLZ Browser**.

![Asistente clásico de XLZ Browser con Google seleccionado](asistente.png)

### Mejoras de la 0.14.2

- El único acceso inicial abre el [sitio oficial](https://xlz-browser.pages.dev/). Puedes quitarlo y elegir tus propios sitios. Al actualizar se mantienen tus enlaces personalizados.
- Al pulsar **Finalizar** se abre **Configurar XLZ Browser**, también al reinstalar. El acceso en el escritorio es opcional.
- Al desinstalar puedes conservar tus perfiles o borrar los datos locales, incluidas las contraseñas y la clave local de sincronización. Guarda antes la clave fuera de la carpeta de XLZ. Las actualizaciones automáticas conservan los datos y se ejecutan en silencio.

### Mejoras de la 0.14.1

Windows muestra XLZ Browser como nombre de producto en los componentes auxiliares. Antes de publicar cada actualización se comprueban los nombres en Windows, los idiomas y las páginas internas. Los créditos y las licencias conservan la atribución original.

### Mejoras de la 0.14.0

La nueva pestaña carga el fondo 4K solo cuando la pantalla lo necesita. El menú de Proton prepara sus accesos al abrirlo. La sincronización evita volver a leer el árbol de favoritos si ya conoce todos los enlaces del otro equipo.

Compilé [XLZ-Chromium 159.0.8154.112 desde las fuentes](https://github.com/KrynexNoxis/XLZ-Chromium/actions/runs/50823524382) y probé el cambio de motor con perfiles temporales. Google y DuckDuckGo recuperaron sus pestañas, favoritos y cookies de prueba. También comprobé que uBlock Origin completo sigue bloqueando anuncios.

[Resultados de las pruebas](PRUEBAS.md)

## Lo primero que vas a ver

Al abrir una pestaña tienes el reloj, la fecha, el buscador y el acceso a XLZ Browser. Pulsa **Añadir** para guardar un sitio. Haz clic derecho en un acceso para editarlo o eliminarlo. El engranaje de la esquina superior derecha permite ocultar los accesos y cambiar el fondo. El menú de la izquierda abre las aplicaciones de Proton.

Si ocultas el fondo, el navegador evita preparar la imagen para mostrarla. Si editas los accesos en dos pestañas a la vez, el editor te avisa cuando cambia la lista para que no sobrescribas otro enlace.

**Google viene seleccionado de fábrica.** Si solo quieres hacer una búsqueda en otro sitio, pulsa el icono de la barra de la nueva pestaña. Si cambias a DuckDuckGo desde la configuración general, abrirás un perfil independiente. Tus favoritos siguen en el anterior y vuelven a aparecer al regresar a Google.

## Qué incluye

- **uBlock Origin completo.** Es la versión clásica de la extensión. Puedes desactivarla en el configurador.
- **Extensiones de Chrome Web Store.** En la ficha de cada extensión hay un botón azul para instalarla. Si eliges Bitwarden o Malwarebytes Browser Guard al configurar el navegador, se abrirá la ficha correspondiente para que revises los permisos.
- **Sincronización opcional.** Puedes usar una carpeta compartida, Nextcloud o Google Drive. Los favoritos se combinan y el historial de los demás equipos se consulta por separado. Las contraseñas, las cookies y las sesiones quedan fuera.
- **Ahorro de memoria.** XLZ puede agrupar pestañas del mismo sitio, evitar procesos de reserva y reducir las precargas. En Configuración puedes desactivar el ahorro adicional y gestionar por separado la suspensión de pestañas y sus excepciones.
- **Listas grandes.** XLZ adapta el código de las páginas internas de Chromium para buscar y seleccionar favoritos, actualizar descargas y mostrar más entradas del historial con menos copias de datos.

## Instalación y actualizaciones

Descarga `Instalar.exe` y comprueba la suma SHA-256. Si ya tienes XLZ, guarda tu trabajo, cierra el navegador y selecciona **Reinstalar**. Pulsa **Finalizar**, revisa tus opciones y elige **Empezar a navegar** o, si ya tenías ajustes, **Guardar y abrir**. El panel del navegador está en `chrome://settings/#navegador`.

Si vienes de **Navegador local**, elige **Reinstalar**. La aplicación ahora se llama XLZ Browser y usa el icono del ojo. Los perfiles siguen en la misma carpeta.

**Desde la 0.13.0, las actualizaciones son automáticas.** XLZ Browser consulta GitHub al abrirse y cada seis horas de uso. Si hay una versión estable nueva, descarga el instalador completo, comprueba su firma y espera a que cierres el navegador. Al volver a abrirlo intenta recuperar las pestañas de la sesión anterior. Puedes adelantar la comprobación con **Buscar actualizaciones**.

Desde la 0.13.4, cada perfil recupera sus propias pestañas la primera vez que lo abres después de actualizar. Puedes abrir Configuración primero. XLZ conserva los ajustes locales y deja el primer intercambio automático con otros equipos para el siguiente ciclo. Guarda el trabajo pendiente: las ventanas de incógnito se descartan y cada sitio decide cuándo caduca tu sesión.

Las versiones 0.12.0 y anteriores requieren una actualización manual. Puedes saltarte versiones intermedias.

El actualizador verifica una firma propia de XLZ. El instalador no tiene certificado de Windows. Descárgalo únicamente de las publicaciones oficiales.

![Información de XLZ Browser en modo oscuro](informacion.png)

## Antes de usarlo como navegador principal

[Política de privacidad](PRIVACIDAD.md) · [Soporte](https://github.com/KrynexNoxis/XLZ-Browser/issues)

La base es **XLZ-Chromium 159.0.8154.112** con compatibilidad con Manifest V2. Google Safe Browsing sigue sin estar disponible.

Puedes seguir las [compilaciones del motor desde las fuentes](https://github.com/KrynexNoxis/XLZ-Chromium/actions/workflows/build-x64.yml). Solo se distribuyen con XLZ después de revisar su compatibilidad y probar la actualización de perfiles.

Las versiones hasta la 0.13.4 se retiraron por los [parches posteriores de Chromium](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01147941507.html). Mantén el navegador actualizado.

Las búsquedas se envían al proveedor que elijas. Para comprobar versiones, el navegador consulta la API pública de GitHub. La sincronización viene desactivada. Si la activas, guarda la clave de vinculación fuera de la carpeta compartida: la necesitarás en el segundo equipo.

El lanzador y la sincronización están escritos en Rust. La nueva pestaña y el panel de ajustes van integrados en Chromium. El código propio de XLZ Browser es privado. Este repositorio distribuye los instaladores oficiales y su documentación. [Licencias y componentes de terceros](LICENCIAS.md).

[![Made with Slint](slint.png)](https://slint.dev/)
