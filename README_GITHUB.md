# CONDUtech — versión actualizada

Esta versión mantiene la página existente y **solo sustituye el visual del encabezado** por el diagrama real proporcionado del circuito del prototipo.

## Estructura

```text
index.html
README_GITHUB.md
assets/
└── circuito-condutech.png
```

El `index.html` contiene el HTML, CSS y JavaScript de la página. La imagen del circuito está en `assets/`.

## Publicar en GitHub Pages

1. Sube `index.html`, `README_GITHUB.md` y la carpeta `assets` a la raíz del repositorio.
2. Ve a **Settings → Pages**.
3. En **Build and deployment** usa **Deploy from a branch**.
4. Branch: `main`.
5. Folder: `/ (root)`.
6. Pulsa **Save**.
7. No necesitas seleccionar un tema Jekyll.

> Importante: conserva la carpeta `assets` en la raíz para que la imagen cargue con la ruta `assets/circuito-condutech.png`.
