# Naf-Planner — notas para Claude

La app es `index.html` (HTML + JS sin build). Se publica en Netlify desde esta rama de código.
Es un planificador (clientes, ideas, campañas, contenido, resultados de Meta Ads); no tiene IA dentro.
Cuando el usuario pide guiones o creatividades, Claude los escribe siguiendo `metodos/` y los guarda en los datos:
- Guiones UGC: método `metodos/guionista-avatarhype.md`. Se guardan como `stories` (campo `Script` con el guion completo,
  `Hook`, `CTA`, `Stage` "Redacción", `BrandId`, y `Signal`/`Campaign` si aplica).
- Creatividades en imagen: método `metodos/imagenes-ads-visual-architect.md`. Los prompts van en `stories.ImagePrompts`.
- Usa el perfil de la marca (`DB.brands`) y solo los `assets` con `RightsStatus` Autorizado o Propio como prueba.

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

## Marcas (clientes)

`DB.brands` guarda un registro por cliente. Campos (todos texto; vacío si no se sabe, nunca inventar):

- Básicos: `id` (`brands_` + base36), `Name`, `Color` (Azul, Verde, Ámbar, Rojo, Morado, Verde azulado, Rosa, Gris), `Notes`.
- Audiencia: `WhoHelp` (a quién ayuda), `AudienceMoment` (en qué momento están), `WantChange` (qué intentan cambiar),
  `ProblemWords` (palabras que usan para su problema), `AlreadyTried` (qué ya intentaron).
- Punto de vista: `Believe`, `NotBelieve`, `UsefulTension`, `CanProve` (qué puede probar), `MustNotClaim` (qué NO debe afirmar).
- Oferta: `Offer`, `Promise`, `MainCTA`, `SuccessSignal`.
- Voz: `SoundsLike`, `AvoidSounding`, `WordsWeUse`, `WordsWeAvoid`.
- Producción: `P_Logo`, `P_Colors` (HEX), `P_Fonts`, `P_Style`, `P_Refs`, `P_DontLook`, `P_Address`, `P_Contact`,
  `P_ShootRules`, `P_Platforms`, `P_MusicVoice`, `P_Approval` (quién aprueba y cómo), `P_History` (proyectos y aprendizajes).

Si una marca ya existe (mismo nombre), completa sus campos vacíos en vez de duplicarla.
Otros registros (ideas, campañas, contenido, resultados) apuntan a la marca con `BrandId`.

## Al editar datos

1. Trabaja sobre `origin/datos` recién descargado (el usuario puede haber guardado hace un momento).
2. Cambia solo lo pedido; conserva el resto del JSON tal cual y actualiza `updatedAt`.
3. Valida el JSON antes de hacer commit y haz push a `datos` (un commit por cambio, mensaje en español).
4. Si la app tenía cambios sin subir, mostrará "Hay dos versiones" y el usuario elige combinar.
