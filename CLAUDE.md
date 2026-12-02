# Naf-Planner — notas para Claude

La app es `index.html` (HTML + JS sin build). Se publica en Netlify desde esta rama de código.
Es un planificador (clientes, ideas, campañas, contenido, resultados de Meta Ads); no tiene IA dentro.
Cuando el usuario pide guiones o creatividades, Claude los escribe siguiendo `metodos/` y los guarda en **`DB.scripts`**
(sección "Guiones" de la app):
- Guiones UGC: método `metodos/guionista-avatarhype.md`. Creatividades en imagen: `metodos/imagenes-ads-visual-architect.md`
  (los prompts van en `Body`, con `Kind` "Imagen").
- Campos de `scripts` (`id` = `scripts_` + base36):
  `Title`, `BrandId`, `Kind` (Video UGC, Video de marca, Imagen, Carrusel, Texto de anuncio),
  `Status` (Borrador, Aprobado, Descartado; los nuevos van como Borrador), `Angle` (uno de: Problema / dolor, Identidad, Mecanismo,
  Beneficio / resultado, Rompe-objeciones, Emocional, Estatus / aspiracional, Miedo / pérdida, Tiempo / comodidad, Precio / valor,
  Comparación, Rompe-mitos, Otro), `Persona`, `Pain`, `Hook`, `Body` (guion completo), `CTA`,
  `Awareness` (1 · No sabe que tiene el problema / 2 · Conoce el problema / 3 · Conoce soluciones / 4 · Conoce el producto / 5 · Listo para comprar),
  `Campaign`, `Signal`, `WrittenOn` (fecha), `WhyItConverts`, `Notes`.
- **Rellena siempre `Angle`, `Persona` y `Pain`**: con eso la app calcula qué ángulo, persona y dolor funcionan en Meta.
  Reutiliza los textos de `Persona` y `Pain` que ya existan para ese cliente (mismas palabras) para que se agrupen.
- Una variante = un registro aparte (p. ej. "Miedo a quedar artificial · v2").
- Usa el perfil de la marca (`DB.brands`): como prueba, solo lo que diga `CanProve`; respeta `MustNotClaim`.

La cadena es: idea (`signals`) → guion (`scripts`) → pieza (`stories`, con `ScriptId`) → anuncio medido (`results`, con `Story`).
Las piezas solo se crean cuando el usuario lo pide (normalmente las crea él con "→ Crear pieza" cuando el guion se va a producir).

## Datos del usuario

Viven en la rama **`datos`**, archivo **`naf-data.json`**. La app los guarda ahí automáticamente
(API de contenidos de GitHub) y recarga cuando el archivo cambia. Para leerlos:

    git fetch origin datos && git show origin/datos:naf-data.json

Formato:

    { "app": "naf-planner", "version": 1, "updatedAt": "<ISO>",
      "DB": { "brands": [], "signals": [], "campaigns": [], "sprints": [],
              "stories": [], "scripts": [], "assets": [], "results": [], "meetings": [] },
      "CHATS": [ ...conversaciones del Guionista... ],
      "IMG_CHATS": [ ...conversaciones de Imágenes... ] }

- Cada registro tiene `id` único (formato de `uid()`: prefijo + `_` + base36, p. ej. `signals_m3x9k2abcd`).
- Campos y valores permitidos de cada entidad: objeto `SCHEMA` en `index.html`.
  Los `select` solo aceptan sus `options`. Etapas de `stories.Stage`: Idea, Guion, Grabación, Edición, Aprobación cliente,
  Lista, Programada, Publicada, Archivada. Las piezas tienen además `ScriptId`, `Owner` (responsable) y `DueDate` (fecha límite).
- `campaigns` tiene `Budget` (presupuesto de pauta en USD), `StartDate`, `EndDate`.
- `meetings` (reuniones): `Title`, `BrandId`, `Date`, `Agreements`, `NextSteps`, `Notes`, `Attendees`, `Campaign`, `DocUrl`.
- `sprints` y `assets` ya no se usan en la app (se conservan en el JSON; no los borres ni los llenes).
  Tampoco se usan `signals.Strength` ni `results.RepurposeQueue`.
- Relaciones: `BrandId`, `Campaign`, `Sprint`, `Signal`, `Story`… guardan el `id` del registro relacionado.
- Fechas: `YYYY-MM-DD`.

## Marcas (clientes)

`DB.brands` guarda un registro por cliente. Campos (todos texto; vacío si no se sabe, nunca inventar):

- Básicos: `id` (`brands_` + base36), `Name`, `Color` (Azul, Verde, Ámbar, Rojo, Morado, Verde azulado, Rosa, Gris), `Notes`,
  `FilesUrl` (enlace a la carpeta de archivos del cliente).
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
