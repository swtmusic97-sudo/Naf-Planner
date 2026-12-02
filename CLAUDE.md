# Naf-Planner — notas para Claude

La app es `index.html` (HTML + JS sin build). Se publica desde esta rama de código.

## Datos del usuario

Viven en la rama **`datos`**, archivo **`naf-data.json`**. La app los guarda ahí automáticamente
(API de contenidos de GitHub) y recarga cuando el archivo cambia. Para leerlos:

    git fetch origin datos && git show origin/datos:naf-data.json

Formato:

    { "app": "naf-planner", "version": 1, "updatedAt": "<ISO>",
      "DB": { "brands": [], "signals": [], "campaigns": [], "sprints": [],
              "stories": [], "assets": [], "results": [] },
      "CHATS": [ ...conversaciones del Guionista... ],
      "IMG_CHATS": [ ...conversaciones de Imágenes... ] }

- Cada registro tiene `id` único (formato de `uid()`: prefijo + `_` + base36, p. ej. `signals_m3x9k2abcd`).
- Campos y valores permitidos de cada entidad: objeto `SCHEMA` en `index.html`.
  Los `select` solo aceptan sus `options` (p. ej. Stage: Idea, Redacción, Lista, Programada, Publicada, Archivada).
- Relaciones: `BrandId`, `Campaign`, `Sprint`, `Signal`, `Story`… guardan el `id` del registro relacionado.
- Fechas: `YYYY-MM-DD`.

## Al editar datos

1. Trabaja sobre `origin/datos` recién descargado (el usuario puede haber guardado hace un momento).
2. Cambia solo lo pedido; conserva el resto del JSON tal cual y actualiza `updatedAt`.
3. Valida el JSON antes de hacer commit y haz push a `datos` (un commit por cambio, mensaje en español).
4. Si la app tenía cambios sin subir, mostrará "Hay dos versiones" y el usuario elige combinar.
