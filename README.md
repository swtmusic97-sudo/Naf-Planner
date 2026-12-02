# Naf-Planner

Planificador de contenido como página web en un solo archivo (`index.html`): clientes, ideas, guiones, contenido (con etapas de producción, responsable y fecha límite), calendario, campañas con presupuesto, resultados y métricas de Meta Ads, reuniones e informe mensual por cliente. Es el lugar donde se planifica; los guiones e ideas los escribe Claude y los guarda aquí.

## Cómo usarlo

- **Publicado:** conecta este repo a Netlify (Add new site → Import from GitHub). Sin build command y sin publish directory. El repo puede seguir privado.
- **En tu ordenador:** abre `index.html` con el navegador.

## Meta Ads

En **Campañas** o **Resultados** → **Importar informe de Meta**: sube el CSV o Excel exportado del Administrador de anuncios
(pestaña Anuncios → Informes → Exportar datos de la tabla). Cada anuncio queda como un resultado enlazado a su campaña, y la app
calcula CTR, CPM, CPC, coste por compra o lead, ROAS, frecuencia, hook rate y hold rate. Volver a importar el mismo periodo
actualiza los números en vez de duplicarlos. Moneda por defecto: USD.

Para comparar meses, exporta con **Desglose → Por tiempo → Mes** (o un archivo por mes). En Resultados puedes filtrar
por campaña y mes, y ver la tabla "Comparar" mes a mes o por campaña.

Cada anuncio se enlaza a su **pieza** de Contenido (solo, si el anuncio en Meta se llama igual que la pieza). Las piezas en
pauta pasan a "Publicada". Como cada pieza viene de un **guion** con su ángulo, persona y dolor, Resultados muestra
"¿Qué está funcionando?" por ángulo, persona, dolor, tipo o guion.

## Flujo de trabajo

Idea → **Guion** (lo escribe Claude) → **Pieza** (Grabación → Edición → Aprobación cliente → Publicada, con responsable y
fecha límite) → **Anuncio** importado de Meta → **Informe mensual** del cliente (imprimir o PDF, o copiar el resumen para WhatsApp).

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

## Métodos de escritura

Los métodos que usa Claude para escribir guiones y creatividades están en `metodos/`
(AvatarHype para guiones UGC, Ads Visual Architect para imágenes). No se publican en la web.
