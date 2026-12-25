# XLZ Browser · Guía de uso

> **Descargas suspendidas por seguridad.** Esta guía documenta las versiones anteriores. No instales copias antiguas. Consulta el [estado de la próxima versión](https://xlz-browser.pages.dev/#descargar).

Google viene seleccionado al configurar el navegador por primera vez, tanto para la barra de direcciones como para la nueva pestaña. Puedes elegir DuckDuckGo. Las actualizaciones conservan la selección anterior.

El lanzador, la sincronización y las ventanas propias se ejecutan en Rust. Chromium conserva las pestañas, barra de direcciones, descargas y páginas de configuración. Cierra todas las ventanas del navegador antes de actualizar.

**Nueva pestaña integrada.** Ctrl+T abre una implementación propia de la vista configurada en Fluent New Tab 4.14. Incluye fondo del Porsche, reloj de 24 horas, fecha en español, tema oscuro, menú de Proton y seis accesos. El perfil Google comienza con Google y el privado con DuckDuckGo. Pulsa el icono del buscador para cambiarlo o el engranaje para personalizar la página. Haz clic derecho para editar un acceso o arrástralo para moverlo. Los cambios se guardan localmente.

El instalador contiene la imagen original y los enlaces predeterminados. Revísalos antes de compartirlo. No incluye la extensión ni su catálogo completo de funciones. Si ya usabas una extensión de nueva pestaña, desactívala en `chrome://extensions` para ver la página integrada.

En perfiles antiguos, Chromium puede impedir el cambio de buscador por preferencias protegidas de una extensión retirada. Si una palabra se abre como `http://palabra`, revisa `chrome://settings/search`. Reinstalar conserva el perfil y sus preferencias. El instalador no corrige registros antiguos automáticamente.

Abre **Instalar.exe** en Windows x64. Es un instalador completo sin descargas adicionales. Instala el programa para el usuario actual en `%LOCALAPPDATA%\Programs\ProyectoNavegador`, crea accesos en Inicio y el escritorio y registra el desinstalador en Aplicaciones instaladas. La carpeta de Documentos es el proyecto de desarrollo, no la instalación. Para llevarlo a otro equipo solo necesitas `Instalar.exe`.

Si ya usabas una versión de Documentos, cierra sus ventanas y utiliza el nuevo acceso del escritorio. Los perfiles conservan su ubicación; las extensiones cuyo identificador depende de la ruta, como uBlock, pueden necesitar reconfiguración.

| Modo | Motor | Buscador inicial | uBlock Origin completo |
|---|---|---|---|
| Google (predeterminado) | Ungoogled Chromium 159 | Google | Sí |
| Privado | Ungoogled Chromium 159 | DuckDuckGo | Sí |

La primera opción envía las consultas a Google. La sincronización de Chrome y Google Safe Browsing no están disponibles. Los sitios y extensiones que uses pueden comunicarse con terceros, incluido Google.

## Uso

Abre **⋮ → Configuración → XLZ Browser** o escribe `chrome://settings/#navegador` en la barra de direcciones. El acceso **Configurar XLZ Browser** también abre esta sección después de la configuración inicial.

- Bitwarden y uBlock vienen seleccionados inicialmente. Puedes desmarcarlos y añadir Malwarebytes Browser Guard. Abre Bitwarden desde el icono de extensiones para iniciar sesión. No se importan credenciales.
- Para cambiar el guardado: **XLZ Browser → Guardar contraseñas en XLZ Browser → Activar** → esperar 5 segundos → **Aceptar**. Puedes desactivarlo desde el mismo panel. Desactivarlo no borra claves ya guardadas.
- Elige el buscador, los complementos y el ahorro adicional. Pulsa **Guardar cambios** y vuelve a abrir el navegador tras cerrar todas las ventanas. Cada buscador tiene un perfil propio. Volver al anterior recupera sus datos. Usa el acceso del escritorio, no `XLZ Browser.exe`.
- Desde 0.7 las opciones propias funcionan sin extensiones. Bitwarden, uBlock Origin y Malwarebytes son complementos opcionales de terceros. La actualización retira «Servicios internos del navegador».
- Usa el acceso del navegador para abrir una ventana normal: `Navegador.exe` permanece abierto junto a Chromium y atiende la sección integrada mediante un canal privado de Windows. No hay un puerto de red de control. Al inicializar un buscador o sincronizar pueden aparecer brevemente pestañas internas en segundo plano.
- Si el lanzador detecta ajustes ilegibles, conserva el archivo como `ajustes.invalido-<id>.bak` en `%LOCALAPPDATA%\ProyectoNavegador` y abre el configurador. El perfil y el historial permanecen en su ubicación.
- **Ahorro de memoria adicional** (activo por defecto): permite compartir procesos entre pestañas del mismo sitio, evita mantener un proceso de renderizado de reserva y reduce la precarga de páginas. Chromium puede liberar cachés al congelar una pestaña. Algunas páginas podrían tardar más en abrirse. Si lo prefieres, desactiva el ahorro en el configurador y reinicia desde el acceso local. La suspensión de pestañas y sus excepciones se gestionan en `chrome://settings/performance`.
- El navegador mantiene procesos separados para sitios, gráficos y extensiones. Puedes consultar su consumo con **Mayús + Esc**. Si tienes varias pestañas de inicio abiertas, cada una retira el fondo tras 15 segundos en segundo plano y lo restaura al volver, sin borrar la búsqueda que estabas escribiendo.
- Abre otra vez `Instalar.exe` para **Reinstalar** o **Desinstalar**. También puedes desinstalar desde Configuración → Aplicaciones. Se conservan los datos de `%LOCALAPPDATA%\ProyectoNavegador`, incluida la vinculación. Si vas a dejar de usar el equipo, desvincúlalo antes.

## Instalar desde Chrome Web Store

Abre una ventana normal desde el acceso del navegador. En **Configuración → XLZ Browser → Abrir Chrome Web Store**, busca una extensión y abre su ficha. Pulsa el botón azul **Instalar extensión** a la derecha del título. Revisa el nombre y los permisos en el diálogo de Chromium. Gestiona las extensiones en `chrome://extensions/` dentro del mismo perfil.

Chromium descarga el paquete para leer los permisos. Si cancelas, el navegador retira la copia nueva de Descargas tras cerrar el diálogo. Puede tardar unos segundos. Si el archivo se renombró manualmente o el navegador no puede identificarlo con seguridad, lo conserva.

El motor también puede mostrar solicitudes de instalación desde otras páginas. Rechaza las que no hayas iniciado en la tienda oficial. No se garantiza la actualización automática ni la compatibilidad de extensiones que dependan de servicios exclusivos de Chrome. En el instalador público, Bitwarden y Malwarebytes se ofrecen desde la tienda. Si las instalas allí, actívalas, desactívalas o elimínalas en `chrome://extensions/`. Los interruptores del panel permiten solicitar la ficha al reiniciar. uBlock Origin se incluye localmente.

## Vincular dos equipos

1. Abre **Configuración → XLZ Browser → Sincronización privada → Vincular equipo**. El proveedor y la clave se gestionan en una ventana de tema oscuro. También puedes abrirla desde Inicio. Si el equipo ya está vinculado, pulsa **Administrar vinculación**.
   La ventana adapta su altura al proveedor. Si ya está abierta, al volver a solicitarla se recupera esa misma ventana. Puedes usar **Esc** para salir o cancelar una conexión en curso.
2. Selecciona un proveedor y guarda la **clave de vinculación** generada para el primer equipo, por ejemplo en Bitwarden. Es independiente de los datos de acceso del proveedor.
   Para una carpeta nueva usa la clave aleatoria de 256 bits que aparece al abrir la ventana. **Generar clave** la reemplaza antes de vincular. Para recuperar una copia existente necesitas su clave original de 44 caracteres. Pegar una clave solo permite abrir una copia que ya exista. La clave vuelve a ocultarse al cambiar de ventana.
   Las carpetas nuevas usan AES-256-GCM. Actualiza todos los equipos antes de crear una: 0.7.2 no puede abrir el formato nuevo. Las carpetas anteriores conservan AES-256-CBC con HMAC-SHA256 y su clave original. Windows protege la clave y el índice de duplicados de este usuario. Esto no cifra todo el perfil de Chromium, no oculta al proveedor los tamaños y fechas de los archivos ni protege una sesión de Windows comprometida. No hay garantía de invulnerabilidad cuántica.
   - **Google Drive → Drive para escritorio (recomendado):** inicia sesión en la aplicación oficial de Google, pulsa **Elegir carpeta**, selecciona **Mi unidad** y pulsa **Vincular equipo**. Se crea `Navegador-Sync` dentro. Usa la misma ubicación en ambos equipos y deja que Drive termine de sincronizar. Si usas varias cuentas comprueba que la unidad detectada es la correcta.
   - **Google Drive → Conexión directa:** puedes elegir el JSON de un cliente OAuth propio de escritorio o usar el cliente compartido de rclone. Pulsa **Continuar con Google**. Estos dos modos usan `drive.file` sin requerir Drive para escritorio. El error 403 `rate_limit_exceeded` del cliente compartido indica que Google ha limitado las altas de esa aplicación. Pulsa **Cancelar conexión** y cambia a Drive para escritorio o a un cliente propio. Utiliza el mismo proyecto OAuth en ambos equipos: los archivos de otro cliente pueden no ser visibles.
   - **Nextcloud:** indica la dirección HTTPS del servidor (incluida su subcarpeta si existe) o la URL WebDAV que muestra Archivos, tu usuario y una contraseña de aplicación de Ajustes personales → Seguridad. Pulsa **Vincular equipo**. No requiere cliente de escritorio.
   - **Carpeta:** elige una carpeta que ambos equipos compartan mediante OneDrive, Dropbox o red. Se crea `Navegador-Sync` dentro. Pulsa **Vincular equipo**.
3. Reinicia el navegador del primer equipo y espera al primer intercambio. En el segundo selecciona el mismo proveedor y cuenta o la misma carpeta **padre**. Antes de conectar sustituye la clave generada por la del primer equipo. En Nextcloud puedes usar una contraseña de aplicación distinta para cada dispositivo. Usa el mismo buscador para acceder al mismo perfil.
4. El intercambio se realiza al iniciar y cada 15 minutos con el navegador abierto. En el primer arranque de cada perfil tras actualizar, XLZ espera al siguiente ciclo para respetar los ajustes locales. En **Configuración → XLZ Browser** puedes ver el estado y pulsar **Sincronizar ahora**.
5. Elige **No sincronizar** aquí o en la ventana de vinculación para usar solo este equipo. Si hay una cuenta vinculada, se pausan los nuevos intercambios hasta pulsar **Reanudar sincronización**. Se conserva la clave. Una transferencia ya iniciada puede terminar.
6. Para quitar la vinculación, pulsa **Administrar vinculación → Desvincular este equipo** y reinicia. Esto no borra los archivos compartidos. Si quieres retirar el acceso remoto, revoca también el permiso de rclone en Google o la contraseña de aplicación en Nextcloud.

Se utiliza un proveedor a la vez. La nube se actualiza con el navegador abierto; los cambios recibidos en las extensiones y en el ahorro se aplican al volver a abrir el navegador después de sincronizar.

Si guardaste ajustes mientras la carpeta compartida estaba desconectada, vuelve a abrir el navegador cuando esté disponible. Se reintentará publicar los ajustes locales antes de importar los de la carpeta. En Nextcloud y Drive directo se vuelve a publicar la instantánea del equipo activo si falta en el servidor.

Los favoritos se combinan en una carpeta común. Consulta las URL HTTP(S) recientes de otros dispositivos en **Configuración → XLZ Browser → Historial de otros equipos** (hasta 2.500 entradas en 90 días, con límite por tamaño). No se insertan como visitas locales. No se reproducen la estructura de carpetas, títulos editados ni eliminaciones remotas. La selección de Bitwarden, uBlock Origin y Malwarebytes y el ahorro adicional se actualizan al abrir el lanzador; prevalece el último guardado disponible. Las extensiones externas, sus datos internos, las contraseñas, cookies y sesiones quedan fuera. El historial puede incluir información personal en las URL. Solo se publican archivos cifrados. Guardar la clave por separado de la carpeta compartida.

## Alcance

El único motor es Ungoogled Chromium, con parches contra IA y servicios de Google. Las reglas adicionales bloquean destinos conocidos, no garantizan cero telemetría. El motor y uBlock se actualizan cuando la versión publicada de XLZ Browser incluye cambios en esos componentes. Las listas de uBlock pueden actualizarse por separado.

Desde la 0.13.0, XLZ Browser busca actualizaciones estables al iniciar y cada seis horas mientras está abierto. Para adelantar la consulta, usa **Configuración → XLZ Browser → Buscar actualizaciones**. La descarga se verifica en segundo plano. Cierra todas las ventanas, incluidas las de configuración, para que se instale. Cuando vuelvas a abrir el navegador, intentará restaurar la sesión. Guarda los formularios pendientes antes de cerrar.

Si falla la descarga o la firma, el navegador descarta el archivo y vuelve a intentarlo en una consulta posterior. Consulta el último resultado del instalador en `%LOCALAPPDATA%\ProyectoNavegador\actualizacion.txt`. Las versiones anteriores a la 0.13.0 necesitan una última reinstalación manual desde GitHub.

Los perfiles de Google y DuckDuckGo se recuperan por separado, también si abres primero Configuración. Se respetan las reglas de borrado de cookies al cerrar y la caducidad de cada sitio. No se restauran ventanas de incógnito. Si XLZ indica que `ajustes.json` no se puede leer, revisa los permisos y el archivo antes de continuar. Solo si quieres reconfigurar el navegador, ejecuta `Navegador.exe --recuperar`: apartará el archivo inválido como copia `.bak`.

Mantenimiento: [Licencias](LICENCIAS.md) · [Versiones](https://github.com/KrynexNoxis/XLZ-Browser/releases).
