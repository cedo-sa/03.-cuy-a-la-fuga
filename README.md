# 🐹 Cuy a la Fuga

Eres un cuy que escapó en la cocina de la abuela. ¡Hoy toca cuy al horno!
Corre, salta a las mesas, tira todo lo que puedas y come lechugas antes de que te alcance la escoba.

## Cómo jugar

| Acción | Teclado | Celular |
|---|---|---|
| Cambiar de dirección (el cuy siempre corre) | Flechas o WASD | Arrastrar el dedo (lado izquierdo) |
| Saltar | Espacio | Botón SALTAR |
| Correr | Shift (gasta energía) | Botón CORRER |
| Silenciar | M | Botón 🔊 |

**Puntos:**
- Tirar cosas da puntos. Si encadenas varias, el puntaje se multiplica (hasta x8).
- Cada plato o jarra que se rompe da puntos extra.
- Cada lechuga da +25 y velocidad, pero el cuy engorda.
- Cada segundo que sigues libre suma +5.

**Truco:** escóndete bajo las mesas. Tú cabes y la abuela no.

**La casa** tiene 3 habitaciones unidas por puertas de vaivén: **cocina**, **comedor** y **patio**.

**Quién te persigue:**
- **La abuela** (desde el inicio): va derecho hacia ti. Si te pierde de vista, va a donde te vio por última vez.
- **El perro** (a los 20 segundos): torpe. Si estás lejos, olfatea y recorre las habitaciones.
- **La tía** (a los 45 segundos): intenta encerrarte por el lado contrario a la abuela. Si no te ve, busca en otra habitación.
- ¡Ojo! Romper cosas hace ruido y delata dónde estás.

**Los señores de las mesas** se asustan si los chocas (+20 puntos), y de vez en cuando se ríen, brindan, se estiran o saludan.

**Si te atrapan:** el que te atrapa te lanza volando a la cocina, donde la comadre te recibe, te pela y te mete a la olla, que siempre está hirviendo 🍲. El cuy grita, se sacude y salpica, hasta que la comadre lo tapa.

**Detalles peruanos:** manteles de aguayo, platos de cuy chactado en las mesas y una mesita de despacho junto a la olla.

## Voces reales
Las voces salen de la computadora. Suenan más naturales en **Microsoft Edge**, que tiene voces "Natural".
Para usar tu propia voz, graba las frases y sigue las instrucciones de `sonidos/LEEME.txt`.

## Cómo abrirlo
Abre `index.html` con doble clic en Chrome o Edge. Necesita internet, porque carga la librería 3D (Three.js) desde la web.

## Con qué está hecho
- **HTML + JavaScript** y la librería **[Three.js](https://threejs.org)** para el 3D.
- Todos los modelos, sonidos y música están generados con código: no hay archivos de imagen. Los audios de voz son opcionales (carpeta `sonidos/`).

## Ideas para próximas versiones
- [ ] Más niveles: el mercado, la chacra, una pollería
- [ ] El perro de la casa como enemigo
- [ ] Gorritos y disfraces para el cuy
- [ ] Tabla de puntajes en línea
- [ ] Multijugador: varios cuyes contra la abuela
- [ ] Publicarlo en itch.io y en Discord Activities
