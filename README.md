# Naf-Planner

Planificador de contenido como página web en un solo archivo (`index.html`): marcas, ideas, campañas, sprints, contenido, calendario, assets y resultados, más el **Guionista** (guiones UGC) y **Imágenes** (prompts visuales) con IA.

## Cómo usarlo

- **En tu ordenador:** abre `index.html` con el navegador (doble clic). No requiere instalar nada.
- **Publicado en internet:** sube el repo a cualquier hosting estático (GitHub Pages, Netlify, Vercel, Cloudflare Pages). `index.html` es la página principal.

## Datos

Todo se guarda **en el navegador** (IndexedDB) del dispositivo que uses. No hay servidor ni cuentas.
Para pasar tus datos a otro navegador o hacer copia de seguridad: menú lateral → **Exportar datos (JSON)** / **Importar datos (JSON)**.

## IA (Guionista e Imágenes)

Las funciones de IA llaman directamente a la API de Claude con tu propia API key:

1. Crea una key en <https://console.anthropic.com/settings/keys>.
2. En la app: menú lateral → **⚙ Ajustes de IA (API key)** → pega la key y elige el modelo.

La key se guarda solo en ese navegador y se envía únicamente a `api.anthropic.com`. Úsala en dispositivos tuyos; si publicas la página, cada visitante tiene que poner su propia key (la tuya no viaja con la página).
