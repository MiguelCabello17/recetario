# Recetario

App web instalable (móvil y ordenador) con las recetas de Miguel: buscador, categorías, favoritas, lista de la compra y modo cocina paso a paso. Funciona sin conexión.

## Instalarla

- **iPhone / iPad:** abre la web en Safari → botón Compartir → «Añadir a pantalla de inicio».
- **Android:** abre la web en Chrome → «Instalar app» (o menú ⋮ → «Instalar aplicación»).
- **Ordenador (Chrome / Edge):** icono de instalar en la barra de direcciones, o el botón «Instalar app» de la propia web.

## Cómo se actualiza

Todas las recetas están en `recetas.json`. Al cambiar ese archivo en este repositorio, GitHub Pages publica la nueva versión en un minuto o dos, y la app la recoge la próxima vez que se abra con conexión. No hace falta reinstalar nada.

Favoritas y lista de la compra se guardan en cada dispositivo.

## Archivos

- `index.html` — la app.
- `recetas.json` — las recetas.
- `manifest.webmanifest`, `icons/` — nombre e iconos para instalarla.
- `sw.js` — permite usarla sin conexión.
