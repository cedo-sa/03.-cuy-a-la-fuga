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
- **LA COCINA:** el piso, las paredes exteriores, las mesas (`addTable`) y los obstáculos sólidos (`addSolid`).
- **HABITACIONES:** `ROOMS` (cocina, comedor, patio), `DOORS` (puertas de vaivén), `addWall`, la decoración de cada habitación, `updateDoors` y `updateWalls` (vuelven transparentes las paredes que tapan la cámara).
- **PERSONAJES:** `makeCuy()` y `makeAbuela()`, hechos con figuras simples de Three.js.
- **OBJETOS:** `makeCuyPlato` (cuy chactado servido), `aguayoTex` (manteles típicos, `addTable(..., { aguayo: true })`). `KINDS` define los objetos que se pueden tirar (puntos, si se rompen, cómo se ven).
- **SONIDO:** sonidos y música generados con Web Audio, sin archivos.
- **VOZ:** `Voz` usa grabaciones reales de `sonidos/` si están en `sonidos/lista.js`; si no, usa la voz del navegador. `FRASES` tiene todo lo que dicen los personajes.
- **IA:** `navTo` (pasar por las puertas), `chaseGoal` (roles: abuela 'directo', tía 'emboscada', perro 'olfato'), `freeDir` (rodear obstáculos).
- **ACTUALIZACIÓN:** `updateCuy`, `updateAbuelas`, `updatePerro`, `updateComensales`, `updateItems` y `loop`.
- **ESCENA FINAL:** la `comadre` y su `olla` están siempre en la cocina (`updateOlla`, con la fogata prendida). `caught` empieza la escena y `updateCut` la anima por fases: grab → windup (lo hace girar) → fly (lo lanza a la cocina) → catch (la comadre lo recibe) → pluck → drop → cook. `cutCam` mueve la cámara en cada fase. La `tapa` de la olla tiene estados 'pot', 'hand' y 'aside' (`tapaTo`). `poseCuy` gira al cuy sobre su centro, para que no atraviese el piso.

## Reglas
- No agregues herramientas de compilación (npm, Vite, etc.) sin preguntar. El juego debe seguir abriéndose con doble clic.
- Mantén los textos del juego en español.
- Si el archivo pasa de unas 1.500 líneas, propón separarlo en varios archivos y explica por qué.
- Prueba los cambios abriendo el juego en el navegador.
