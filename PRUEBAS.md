# XLZ Browser · Pruebas de la 0.14.3

En Windows x64 se comprobó que el asistente clásico se abre tras **Finalizar** al instalar y reinstalar. Se probaron los interruptores, el cambio de buscador, el cierre sin guardar y el inicio del navegador. Se verificó la navegación con teclado con escalas simuladas del 100 %, 125 %, 150 % y 200 % en una pantalla.

La instalación de laboratorio conservó 23 archivos de prueba. Al pasar de la 0.14.2 a la 0.14.3, Google y DuckDuckGo recuperaron dos pestañas por perfil, cookies de prueba, favoritos, ajustes, accesos personalizados y almacenamiento local. La actualización silenciosa no abrió el asistente.

Pasaron 12 pruebas de Rust, la actualización con una sesión activa y la comprobación de marca en 50 idiomas y cinco páginas internas. uBlock Origin completo bloqueó una solicitud de publicidad. No se probó la vinculación a una cuenta remota ni el uso de varios monitores.

## Pruebas de la 0.14.2

| Prueba en Windows x64 con datos temporales | Resultado |
| --- | --- |
| Nueva pestaña | En las dos páginas de inicio se comprobó el enlace oficial, la edición, la eliminación y el respeto a listas vacías o personalizadas. |
| Migración desde la 0.14.1 | Google y DuckDuckGo recuperaron dos pestañas por perfil, cookies de prueba, favoritos, ajustes, accesos añadidos y almacenamiento local. |
| Instalación y reinstalación | El asistente se abrió al pulsar **Finalizar** en ambos casos. Se probó el acceso de escritorio activado y desactivado. |
| Actualización | La actualización esperó al cierre. Se conservaron los hashes de 23 archivos de prueba al reinstalar, conservar perfiles y actualizar en silencio. |
| Desinstalación | Se probaron la cancelación, la conservación y la eliminación local. Al limpiar se preservaron los archivos de una carpeta externa enlazada. |
| Compatibilidad | Pasaron 12 pruebas Rust, la comprobación de marca en 50 idiomas y cinco páginas internas, y el bloqueo de una petición publicitaria con uBlock Origin completo. |

Las pruebas de instalación usaron una variante de laboratorio con rutas aisladas. Cada sitio decide cuándo caduca la sesión de una cuenta.

## Pruebas de la 0.14.1

Se verificaron los nombres de producto de los componentes de Windows, las etiquetas de 50 idiomas y cinco páginas internas. Una prueba con un auxiliar de la versión anterior comprobó que la publicación se detiene si reaparece el nombre antiguo del producto. Los créditos, las licencias y los identificadores técnicos del motor se conservan.

Al pasar de la 0.14.0 a la 0.14.1, los dos perfiles de prueba recuperaron pestañas, cookies persistentes, favoritos, ajustes y almacenamiento local. Las páginas pueden solicitar un nuevo inicio de sesión cuando caducan las cookies o se revoca el acceso. Se verificó el bloqueo de una petición publicitaria mediante uBlock Origin.

## Pruebas de la 0.14.0

La [compilación x64](https://github.com/KrynexNoxis/XLZ-Chromium/actions/runs/50823524382) procede del commit `a44c4f1c540a12b74c7939bcb248c1388a6855ec`.

| Prueba con perfiles temporales | Resultado |
| --- | --- |
| Migración desde 0.13.4 | Ambos perfiles recuperaron pestañas, cookies, favoritos, ajustes y almacenamiento local. |
| Extensiones | uBlock Origin MV2 bloqueó una petición publicitaria. Se cargaron Bitwarden y Malwarebytes. Se probó la instalación y la cancelación desde la tienda. |
| Sincronización | Pasaron las pruebas locales, WebDAV, pausa y compatibilidad con el formato cifrado anterior. |
| Actualización | Pasaron 12 pruebas Rust y la actualización de laboratorio. Se conservaron 13 archivos de prueba. |
| Nueva pestaña | El fondo se recuperó al volver a la pestaña y se conservó el texto escrito. |

## Rendimiento

El módulo inicial de la nueva pestaña pasó de 1 650 021 a unos 309 000 bytes sin comprimir. En las dos páginas de inicio se verificó que el módulo de la imagen original se carga al pasar a una ventana de 2000 píxeles y que se vuelve a la imagen compacta al reducirla a 1366.

En una prueba sintética con 20 000 favoritos y 2500 enlaces ya conocidos, procesar una copia entrante pasó de 18,2 a 3,2 ms de mediana (11 muestras tras dos de calentamiento). La prueba mide la lógica de importación, sin la red ni el cifrado.

En las pruebas iniciales de migración con nueve pestañas sin extensiones, ambos motores usaron 11 procesos. La memoria privada comprometida fue de 456–464 MiB en .58 y 464–474 MiB en .112. Con tres extensiones, la memoria residente privada varió entre 536 y 796 MiB en .58 y entre 504 y 795 MiB en .112. Dos mediciones por escenario son insuficientes para afirmar que haya un ahorro.

La [revisión .113 de Chromium](https://chromium.googlesource.com/chromium/src/+/d5259508ce2741a8a95a777bc5322901f84ffbf2) solo cambia `chrome/VERSION` respecto a .112 en las fuentes públicas.
