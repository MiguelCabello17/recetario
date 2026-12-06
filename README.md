# Recetario

App web instalable (móvil y ordenador) con las recetas de Miguel: buscador, categorías, favoritas, lista de la compra por secciones del súper, modo cocina paso a paso, nutrición por ración y edición de recetas desde la propia app. Funciona sin conexión.

## Instalarla

- **iPhone / iPad:** abre la web en Safari → botón Compartir → «Añadir a pantalla de inicio».
- **Android:** abre la web en Chrome → «Instalar app» (o menú ⋮ → «Instalar aplicación»).
- **Ordenador (Chrome / Edge):** icono de instalar en la barra de direcciones, o el botón «Instalar app» de la propia web.

## Cómo se actualiza

Todas las recetas están en `recetas.json`. Al cambiar ese archivo en este repositorio, GitHub Pages publica la nueva versión en un minuto o dos, y la app la recoge la próxima vez que se abra con conexión. No hace falta reinstalar nada.

Favoritas y lista de la compra se guardan en cada dispositivo.

## Crear y editar recetas desde la app

- **Nueva receta** (en la portada) y **Editar** / **Borrar** (al pie de cada receta).
- Esos cambios se guardan en el dispositivo, encima de `recetas.json`: las recetas que no toques siguen actualizándose desde este repositorio. En una receta editada, «Volver a la original» descarta tus cambios.
- **Exportar copia** (al final de la portada) descarga todas tus recetas en un `.json`. Sirve para pasarlas a otro dispositivo con **Importar copia** o para hacerlas permanentes para todos: sube ese archivo aquí como `recetas.json`.

## Lista de la compra

Al pulsar «A la compra» en una receta, sus ingredientes van a la lista. Se puede ver **por sección del súper** (fruta y verdura, carnicería, pescadería, lácteos, panadería, pasta y legumbres, conservas, desayuno y dulce, aceite y especias, bebidas, congelados), en el orden en que se suele recorrer la tienda, o **por receta**. La sección se deduce del texto del ingrediente con las reglas de `PASILLOS` en `index.html`.

## Nutrición

Cada receta puede llevar un campo `nutricion` por ración:

```json
"nutricion": { "kcal": 420, "proteina": 36, "hidratos": 47, "grasa": 8, "fibra": 16, "estimada": true, "porcion": "por ración" }
```

`estimada: true` indica que los valores se han calculado a partir de los ingredientes y son orientativos; `porcion` es opcional (p. ej. «por 5 croquetas»). Con estos datos la portada filtra por **Proteicas** (≥ 30 g de proteína), **Ligeras** (≤ 450 kcal), **Bajas en hidratos** (≤ 20 g) y **Ricas en fibra** (≥ 8 g), ordena por proteína, calorías o fibra, y el buscador entiende palabras como «proteica» o «ligera».

## Archivos

- `index.html` — la app.
- `recetas.json` — las recetas.
- `manifest.webmanifest`, `icons/` — nombre e iconos para instalarla.
- `sw.js` — permite usarla sin conexión.
