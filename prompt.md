“NEON REFLEX PADDLE (ARCADE 80s)”
🧠 Contexto general

Diseña un videojuego arcade 2D para móvil y navegador con estética retro de los años 80, inspirado en juegos clásicos de reflejos y precisión tipo “Pong evolutivo”.

El objetivo del juego es entrenar la coordinación y los reflejos del jugador mediante rebotes continuos de una pelota en un entorno cerrado.

🎯 Concepto del juego

El jugador controla una base horizontal (paddle) situada en la parte inferior de la pantalla.

Una pelota rebota continuamente dentro de la pantalla siguiendo leyes simples de física arcade.

El jugador debe evitar que la pelota caiga fuera de la pantalla inferior.

🧩 Mecánica principal
🟢 Control del jugador
El jugador puede mover la base horizontalmente (izquierda/derecha).
La base solo se mueve en el eje X.
Su objetivo es interceptar la pelota en su caída.
🔵 Física de la pelota
La pelota rebota contra:
paredes laterales (izquierda/derecha)
pared superior
base del jugador
El ángulo de rebote depende del punto de impacto sobre la base:
centro → rebote vertical
extremos → rebote diagonal más pronunciado
💀 Sistema de vidas
El jugador comienza con 3 vidas.
Cada vez que la pelota no es interceptada por la base y cae fuera de la pantalla:
pierde 1 vida.
Cuando las vidas llegan a 0 → Game Over.
🧮 Sistema de puntuación
+1 punto por cada rebote exitoso en la base.
Bonus por rachas consecutivas sin fallo (combo).
Multiplicador opcional por nivel.
⏱️ Sistema de dificultad progresiva

El juego se vuelve más difícil con el tiempo:

La velocidad de la pelota aumenta gradualmente.
Cada nuevo nivel incrementa la aceleración base.
Los rebotes se vuelven más rápidos y exigentes.
Opcional: reducción del tamaño de la base en niveles avanzados.
🎨 Estética visual
Estilo arcade 80s neon futurista.
Fondo oscuro tipo espacio o grid digital.
Pelota brillante con efecto glow (cyan o magenta).
Base del jugador con estilo “barra de energía”.
Estela ligera en la pelota para sensación de velocidad.
UI tipo máquina recreativa.
🔊 Sonido
Rebote en base: sonido corto tipo “ping synth”
Rebote en pared: beep más agudo
Fallo (pérdida de vida): sonido grave descendente
Nivel completado o aumento de velocidad: sonido ascendente arcade
🎮 Controles
Móvil:
Arrastrar o tocar izquierda/derecha para mover la base.
PC:
Flechas izquierda/derecha para mover la base.
🧠 Sensación de juego

El juego debe transmitir:

precisión creciente
tensión progresiva
ritmo arcade constante
“flow state” (cada vez más rápido, más difícil, más adictivo)
🏁 Objetivo final

Crear un juego arcade minimalista pero altamente adictivo donde el jugador entra en un ciclo de:

reacción → rebote → velocidad creciente → pérdida o dominio del control