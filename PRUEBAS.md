# XLZ Browser · 0.14.0 en pruebas

La [compilación x64](https://github.com/KrynexNoxis/XLZ-Chromium/actions/runs/50823524382) procede del commit `a44c4f1c540a12b74c7939bcb248c1388a6855ec`.

| Prueba con perfiles temporales | Resultado |
| --- | --- |
| Migración desde 0.13.4 | Ambos perfiles recuperaron pestañas, cookies, favoritos, ajustes y almacenamiento local. |
| Extensiones | uBlock Origin MV2 bloqueó una petición publicitaria. Se cargaron Bitwarden y Malwarebytes. Se probó la instalación y la cancelación desde la tienda. |
| Sincronización | Pasaron las pruebas locales, WebDAV, pausa y compatibilidad con el formato cifrado anterior. |
| Actualización | Pasaron 12 pruebas Rust y la actualización de laboratorio. Se conservaron 13 archivos de prueba. |
| Nueva pestaña | El fondo se recuperó al volver a la pestaña y se conservó el texto escrito. |

Con nueve pestañas sin extensiones, ambos motores usaron 11 procesos. La memoria privada comprometida fue de 456–464 MiB en .58 y 464–474 MiB en .112. Con tres extensiones, la memoria residente privada varió entre 536 y 796 MiB en .58 y entre 504 y 795 MiB en .112. Dos mediciones por escenario son insuficientes para afirmar que haya un ahorro.

La [revisión .113 de Chromium](https://chromium.googlesource.com/chromium/src/+/d5259508ce2741a8a95a777bc5322901f84ffbf2) solo cambia `chrome/VERSION` respecto a .112. El candidato sigue pendiente de distribución.
