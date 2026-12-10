# Instrucciones para Claude Code

## Sobre el proyecto
"Cuy a la Fuga" es un juego 3D para navegador hecho con HTML, JavaScript y Three.js (cargado desde CDN con un importmap).
Por ahora todo el juego está en `index.html`.

## Sobre el dueño
Está aprendiendo a programar desde cero.
- Respóndele siempre en **español sencillo** y explícale en 2 o 3 líneas qué cambiaste y por qué.
- Haz cambios pequeños, uno a la vez, para que pueda probarlos.
- Cuando termines un cambio que funcione, ofrécele guardarlo con un commit de Git usando un mensaje claro en español.

## Cómo está organizado `index.html`
- **AJUSTES DEL JUEGO:** constantes al inicio (velocidades, tiempos, alcance de la escoba). Es lo primero que conviene tocar.
- **LA COCINA:** el piso, las paredes, las mesas (`addTable`) y los obstáculos sólidos (`addSolid`).
- **PERSONAJES:** `makeCuy()` y `makeAbuela()`, hechos con figuras simples de Three.js.
- **OBJETOS:** `KINDS` define los objetos que se pueden tirar (puntos, si se rompen, cómo se ven).
- **SONIDO:** sonidos y música generados con Web Audio, sin archivos.
- **ACTUALIZACIÓN:** `updateCuy`, `updateAbuelas`, `updateItems` y `loop`.

## Reglas
- No agregues herramientas de compilación (npm, Vite, etc.) sin preguntar. El juego debe seguir abriéndose con doble clic.
- Mantén los textos del juego en español.
- Si el archivo pasa de unas 1.500 líneas, propón separarlo en varios archivos y explica por qué.
- Prueba los cambios abriendo el juego en el navegador.
