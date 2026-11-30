# Cómo trabajamos (para continuar en otro chat)

Lee también `CLAUDE.md` (reglas del proyecto). Este archivo explica el **método** y el **estado** actual.

## Reglas de trato con Sara

- Respuestas **cortas, en español, sin emojis**. Interpretar las faltas de ortografía con generosidad.
- **Una sola pregunta por respuesta** como máximo.
- Iconos en lugar de cabeceras o subtítulos.
- **Cambios de diseño o funciones nuevas**: primero se envían propuestas visuales (PNG hechos con Playwright y enviados con `SendUserFile`, normalmente 3 opciones A/B/C) y se espera a que elija. No se implementa antes.
- **Arreglos pequeños de algo ya hecho**: se implementa, se prueba, se sube a la rama de trabajo y se pregunta «¿Ok para subir a main?». **A `main` solo se sube tras su «ok»** (`git push origin HEAD:main`, antes `git fetch origin main` y comprobar que es avance directo).
- Si algo no le gusta («nada», «olvídalo»): se revierte con `git revert` (no reescribir historia) y se vuelve al diseño anterior.
- Siempre enseñar captura de lo hecho cuando es visual.

## Flujo técnico

- Rama de trabajo: `claude/new-session-mqeqhg`. Un push a `main` dispara Cloudflare Workers Builds (producción).
- Probar con `npx vite build` y con Playwright contra `npx vite --port 5199` usando un archivo temporal (`tmp-*.html` + `tmp-*.jsx` en la raíz) que se **borra siempre** al terminar. Las capturas y scripts van al scratchpad, no al repo.
- Commits con el pie de coautoría que indique el sistema.
- No crear PR salvo que lo pida.

## Proyecto

PWA modular de organización personal: React 18 + Vite, Cloudflare Worker, IA Groq, KV. Áreas: Estudios, Salud, Journal, Trabajo, Comida + Calendario, Perfil, Amigos. Reglas clave (de `CLAUDE.md`): interfaz en español, código en inglés y comentarios en español, lo pasado va al historial (reloj), Poppins y colores de `src/data/areas.js`, iconos de trazo de `src/components/Icon.jsx`, widgets S/M/L en `src/widgets/registry.js`, sin datos de ejemplo (preguntas de primera vez en `src/onboarding/flows.js`), el asistente solo propone, secretos solo en el Worker.

## Pendiente por parte de Sara (no es código)

- Renovar `GROQ_API_KEY` (la actual no es válida).
- La GitHub Action «Desplegar» falla por falta de secretos `CLOUDFLARE_API_TOKEN`; el despliegue real es el de Cloudflare Workers Builds (si falla, «Retry build» en el panel).

## Lo hecho recientemente (todo en `main`)

- **Editor de notas** (`src/components/BlockEditor.jsx`): títulos H1–H4; fotos y galerías con tamaño, alineación y título; código con título, subrayador por líneas y banda suave (el color solo afecta al fondo); listas numeradas que siguen contando aunque haya código o viñetas entre medias (`numberAt` en `src/lib/docModel.js`) y lo que cuelga de ellas se mete a la derecha (`inNumberedList`); seleccionar varios bloques y moverlos juntos (botón «Mover» o el asa); pegar desde chat/Markdown/web con formato; copiar y pegar bloques.
- **Exportar a PDF** (`src/lib/exportNotes.js`, `src/components/ExportDialog.jsx`): portada e índice, la vista previa es fiel al PDF, títulos pegados a fotos y código, sangría de lo que cuelga de listas.
- **Importar PDF** (`src/lib/pdfToBlocks.js`, `src/lib/pdfSelection.js`, `src/components/PdfPages.jsx`): seleccionar por recuadro, detección de código.
- **Estudios**: exámenes y entregas en orden cronológico (cuenta atrás con todos los exámenes del día), tareas en cajas por asignatura o etiqueta con edición flotante, vista «Por orden» y franja «Hoy» para arrastrar lo que quieres hacer hoy (`src/pages/study/Tasks.jsx`, campos `planDay`/`planAt`), apuntes junto al PDF eligiendo cualquier documento (`NotesPane.jsx`), varios PDF por tema con pestañas propias (nombre, doble clic para renombrar, × para quitar, + para añadir) y visor limpio (solo páginas y ampliar/alejar), renombrar asignaturas con doble clic.

## Descartado o aparcado

- Exámenes del mismo día con sigla apilada o con el día centrado/alineado a la derecha: no le gustaron; se dejó el diseño original (cabecera «N días · fecha» sobre tarjetas de color).
- Modo oscuro de toda la app: propuesto y aparcado (quería solo el estilo oscuro del código en línea).
- Posibles ideas no pedidas: filtros por etiqueta en Tareas, orden por prioridad.
