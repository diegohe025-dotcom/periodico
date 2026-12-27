# Mi periódico

Periódico diario en formato PWA con 10 noticias explicadas para una niña de 12 años:
2 de Colmenar Viejo/región de Madrid, 2 de España, 2 del mundo, 1 de ciencia y
tecnología, 1 de naturaleza y animales, 1 de cultura y deporte y 1 curiosidad.
Sin publicidad, sin comentarios y sin rastreo. Las favoritas y el progreso de
lectura se guardan solo en el móvil (localStorage).

## Cómo se actualiza la edición diaria

1. Edita `data/editions.json` y añade la edición del día **al principio** del
   array `editions`, con este formato:

   ```json
   {
     "date": "2026-12-28",
     "stories": [
       {
         "id": "identificador-unico",
         "section": "Cerca de ti",
         "title": "Titular claro",
         "text": "Texto breve en lenguaje adaptado a 12 años.",
         "why": "Por qué importa.",
         "word": { "term": "palabra", "definition": "Qué significa." },
         "source": { "name": "Nombre de la fuente", "url": "https://…" }
       }
     ],
     "quiz": [
       {
         "question": "¿Pregunta?",
         "options": ["Opción A", "Opción B", "Opción C"],
         "answer": 0,
         "explanation": "Por qué es esa."
       }
     ],
     "think": "Pregunta para pensar en familia."
   }
   ```

   Las secciones son: `Cerca de ti`, `España`, `Mundo`, `Ciencia y tecnología`,
   `Naturaleza y animales`, `Cultura y deporte` y `Curiosidad`.
   El quiz lleva 3 preguntas; `answer` es el índice (0, 1 o 2) de la opción correcta.

2. Empuja el cambio a la rama `main` de este repositorio.
3. GitHub Pages republica la web en unos minutos y la PWA recoge la edición
   nueva al abrirse (el archivo de ediciones se pide siempre sin caché obsoleta).

## Archivos

- `index.html` — la aplicación completa (estilos y JavaScript incluidos).
- `manifest.webmanifest` e `icon.svg` — instalación en pantalla de inicio.
- `sw.js` — service worker: guarda la app para abrirla sin conexión y pide
  siempre la edición más reciente.
- `data/editions.json` — todas las ediciones, de la más nueva a la más antigua.
