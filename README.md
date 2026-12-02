# Naf-Planner

Planificador de contenido como página web en un solo archivo (`index.html`): marcas, ideas, campañas, sprints, contenido, calendario, assets y resultados, más el **Guionista** (guiones UGC) y **Imágenes** (prompts visuales) con IA.

## Cómo usarlo

- **Publicado:** conecta este repo a Netlify (Add new site → Import from GitHub). Sin build command y sin publish directory. El repo puede seguir privado.
- **En tu ordenador:** abre `index.html` con el navegador.

## Dónde se guardan los datos

1. **En el navegador**, siempre, como copia rápida.
2. **En GitHub** (recomendado): menú lateral → **☁ Guardar en la nube** → pega un token de GitHub.
   Los datos se guardan en `naf-data.json`, en la rama `datos` de este repo. Así:
   - no se pierden aunque borres el navegador,
   - los ves igual en el móvil y en el ordenador,
   - cada guardado queda en el historial de GitHub,
   - Claude (Claude Code) puede leerlos y editarlos. La app carga los cambios sola.

   Token: <https://github.com/settings/personal-access-tokens/new> → *Only select repositories* → **Naf-Planner** → *Contents: Read and write*.

Las imágenes adjuntas en la pestaña Imágenes no se suben a GitHub (solo el texto de las conversaciones).
También puedes hacer copias manuales con **Exportar / Importar datos (JSON)**.

## IA (Guionista e Imágenes)

Menú lateral → **⚙ Ajustes de IA (API key)** → pega una API key de <https://console.anthropic.com/settings/keys> y elige el modelo.
La key se queda solo en ese navegador y se envía únicamente a `api.anthropic.com`.
