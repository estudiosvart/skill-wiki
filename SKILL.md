---
name: wiki
description: Wiki de conocimiento personal siguiendo el patrón LLM Wiki de Karpathy. Ingiere videos y artículos como fuente cruda, mantiene una página por concepto, responde preguntas con citas y revisa la salud de la wiki. Se usa con `/wiki ingerir <enlace>`, `/wiki <pregunta>` o `/wiki revisar`, y cada vez que el usuario pega un enlace de video para aprender.
argument-hint: "ingerir <enlace|archivo> | <pregunta> | revisar"
---

# wiki

Si aprendes viendo videos y construyendo cosas, sin wiki cada video queda como una nota suelta y lo
aprendido no se junta. La wiki es el lugar donde el conocimiento se **acumula**: una página por concepto,
que crece cada vez que una fuente nueva habla de él. La IA la escribe y la mantiene; tú la lees.

Patrón (Karpathy, "LLM Wiki"): tres capas.

1. **Fuentes crudas** — `Conocimiento/Fuentes/`. Transcripciones y artículos tal cual llegaron. Inmutables: se leen, nunca se editan.
2. **Wiki** — `Conocimiento/Videos/` e `Conocimiento/Implementaciones/` (una nota por fuente) y `Conocimiento/Wiki/` (una página por concepto, más `Índice de la wiki.md` y `Registro de la wiki.md`). Esta capa es de la IA.
3. **Esquema** — este archivo y el `AGENTS.md` de tu repo. Define cómo se ingesta, se pregunta y se revisa.

Funciona bien dentro de una bóveda de Obsidian: los enlaces `[[nombre]]` arman el grafo.

---

## Detectar sub-operación

- `ingerir <enlace o ruta>` o un enlace de video pegado → modo **INGERIR**.
- `revisar` → modo **REVISAR**.
- Cualquier otro texto → modo **PREGUNTAR**.
- Vacío → muestra `Wiki/Índice de la wiki.md` resumido en diez líneas y pregunta qué quiere.

---

## Modo INGERIR

1. **Fuente cruda.** Video: baja los subtítulos con `yt-dlp --write-auto-subs --skip-download`, límpialos y guárdalos en `Fuentes/Transcripción - <Título> - <Autor>.md` con marcas por minuto. Si no tiene subtítulos, baja el audio y transcríbelo en local con Whisper. Artículo o PDF: guarda el texto limpio en `Fuentes/articulo-<slug>.md` con frontmatter `tipo`, `fuente`, `autor`, `publicado`. Si la fuente ya existe, no la toques.
2. **Léela completa** y explícala: de qué trata, ideas clave, por qué funciona y qué le sirve al usuario hoy en sus proyectos.
3. **Nota de fuente.** Video → `Videos/<Título en español> - <Autor>.md`. Cosa construida → `Implementaciones/<Título>.md`. La sección `## Fuente cruda` enlaza `[[Transcripción - <Título> - <Autor>]]`.
4. **Páginas de concepto.** Lee `Wiki/Índice de la wiki.md` y decide qué conceptos, técnicas o herramientas de la fuente merecen página:
   - Si la página existe, agrégale lo nuevo en `## Lo que sé` con la fuente y el minuto. Si contradice algo escrito, deja las dos versiones con su fecha y dilo en la respuesta.
   - Si no existe, créala (plantilla abajo). Solo si el concepto puede volver a aparecer en otra fuente; una página de un solo uso no se crea.
   - Entre 3 y 8 páginas por fuente. Si hay más, es que estás creando páginas para detalles.
   - `## Cómo lo uso yo` siempre aterrizado en los proyectos reales del usuario, con sus herramientas reales.
5. **Enlaces.** Las páginas se enlazan entre sí y con la nota de fuente con `[[nombre]]`. Cita el minuto cuando el dato sale de una transcripción: `[[Transcripción - Título - Autor]] min 7`.
6. **Índice y log.** Agrega o actualiza la línea de cada página en `Wiki/Índice de la wiki.md` (grupo correcto, resumen de una línea). Agrega una línea al final de `Wiki/Registro de la wiki.md`.
7. **Respuesta.** Qué páginas se crearon o cambiaron (con enlaces), qué contradijo algo que ya se sabía, y la acción concreta que da apalancamiento hoy. Nada más.

### Plantilla de página de concepto

```markdown
---
tipo: concepto
tema: []
---

# <Concepto>

Una línea: qué es.

## Lo que sé

- <dato> — [[Fuente]] min N (fecha)

## Cómo lo uso yo

## Dudas abiertas
```

---

## Modo PREGUNTAR

1. Lee `Wiki/Índice de la wiki.md` primero. Abre solo las páginas que necesitas. Si hace falta precisión (un número, una frase exacta), ve a la fuente cruda.
2. Responde con citas: `[[pagina]]` y, si aplica, el minuto de la transcripción.
3. Si la wiki no lo sabe, dilo sin rodeos y ofrece ingerir una fuente. No rellenes con conocimiento general sin marcarlo como tal.
4. Si la respuesta junta dos o más fuentes o es una síntesis que vale guardar, créala como página en `Wiki/` con `tipo: sintesis`, enlázala en el índice, anótala en el log y avisa que quedó guardada.

---

## Modo REVISAR

1. Revisa la estructura: enlaces rotos, páginas sin enlaces entrantes, notas fuera del índice y entradas del índice sin archivo. Arregla todo eso directo.
2. Con criterio, lee las páginas y busca:
   - Contradicciones entre páginas o dentro de una página sin fecha que las ordene.
   - Datos con fecha vieja (precios, créditos, modelos disponibles, límites de planes) que conviene reconfirmar. Márcalos con `(reconfirmar)` y la fecha del dato.
   - Conceptos que aparecen en dos o más notas de fuente y no tienen página propia. Créala.
   - `## Dudas abiertas` que una fuente posterior ya respondió. Resuélvelas y enlaza la fuente.
3. Anota la revisión en `Wiki/Registro de la wiki.md` y cuenta en pocas líneas qué arreglaste y qué queda.

---

## Reglas

- `Fuentes/` no se edita. Si una transcripción salió mal, se borra y se vuelve a bajar.
- Nombres de archivo como título: primera letra en mayúscula, con espacios y tildes (`Diseño genérico de IA.md`). Una página por concepto, nunca dos páginas para lo mismo.
- Frontmatter `tipo:` en cada página de `Wiki/`: `concepto`, `tecnica`, `herramienta`, `persona` o `sintesis`. `tema:` con las mismas etiquetas que usan las notas de fuente.
- Todo dato con fecha (precio, créditos, versión de un modelo) va con su fecha y su fuente. Lo que dice un creador es lo que dice el creador, no un hecho.
- Las palabras del usuario se guardan como las dijo. El análisis va en las páginas de la wiki, nunca dentro de sus notas personales.
