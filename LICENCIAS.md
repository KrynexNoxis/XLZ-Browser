# Derechos y componentes de XLZ Browser

El código propio de XLZ Browser es privado. La descarga permite instalar y usar el navegador. Las licencias de los componentes independientes se mantienen, incluidos los derechos de acceso a sus fuentes, modificación y redistribución que correspondan.

- [XLZ-Chromium 159.0.8154.112](https://github.com/KrynexNoxis/XLZ-Chromium/tree/a44c4f1c540a12b74c7939bcb248c1388a6855ec), basado en [Ungoogled Chromium para Windows](https://github.com/ungoogled-software/ungoogled-chromium-windows/tree/159.0.8154.112-1.1). Los créditos y licencias del motor están en `chrome://credits`.
- [uBlock Origin 1.77.4, fuentes y licencia GPLv3](https://github.com/gorhill/uBlock/tree/1.77.4). Se distribuye como extensión independiente con su código. Se añaden dos listas locales al catálogo de filtros, conservando sus URL de actualización: [EasyList Spanish](spa-0.txt) y [AdGuard Spanish/Portuguese](spa-1.txt). Los archivos incluyen la información de sus autores.
  - En XLZ Browser 0.14.4 se modificó `js/biditrie.js` el 28 de diciembre de 2026 para reservar hasta 512 KiB adicionales al ampliar el índice en JavaScript. El código modificado y la licencia se incluyen en `extensiones\ublock\uBlock0.chromium` dentro de la carpeta de instalación. El cambio conserva la licencia de uBlock Origin.
- [rclone 1.76.1](https://github.com/rclone/rclone/tree/v1.76.1) · [Licencia MIT](rclone-LICENSE.txt).
- [Slint](https://slint.dev/) · [Licencia de aplicaciones de escritorio](Slint-LICENSE.md).
- Nueva pestaña inspirada en [Fluent New Tab](https://github.com/snw-mint/fluent-new-tab). Imágenes, iconos y marcas pertenecen a sus respectivos titulares.
