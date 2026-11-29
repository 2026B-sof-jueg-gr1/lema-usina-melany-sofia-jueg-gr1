<p align="center">
  <img src="assets/banner.svg" alt="Luna cruza Ecuador - Game Design Document" width="100%">
</p>

> 🐾 **Luna cruza Ecuador** es un arcade 2D de saltos por casillas donde una perrita blanca recorre la Sierra, la Costa, la Amazonía y Galápagos esquivando buses, taxis, baches y una pantalla que sube sola, para reencontrarse con su familia.

| 🗺️ **4** | 🚕 **9** | 🧣 **5** | 🏁 **100** | 📱 **2** |
|:---:|:---:|:---:|:---:|:---:|
| regiones de Ecuador | obstáculos móviles | skins desbloqueables | puntos para el final | formas de jugar: teclado y táctil |

**Navegación rápida**

| | | |
|---|---|---|
| [1 · Ficha técnica](#1-portada-y-ficha-técnica) | [4 · Narrativa y personajes](#4-narrativa-mundo-y-personajes) | [7 · Alcance y MoSCoW](#7-alcance-técnico-y-plan-de-producción-mvp) |
| [2 · Pilares y MDA](#2-pilares-y-experiencia-mda) | [5 · Niveles y progresión](#5-diseño-de-niveles-y-progresión) | |
| [3 · Core loop y mecánicas](#3-core-loop-y-mecánicas) | [6 · Arte, audio y UI](#6-arte-audio-y-uiux) | |

> 📌 Este documento describe el juego **tal como está construido hoy** (prototipo jugable en Phaser 3). Lo que todavía no existe aparece marcado como *pendiente*.

---

<img src="assets/sec1.svg" alt="Sección 1" width="100%">

## 1. Portada y ficha técnica

| Campo | Detalle |
|---|---|
| 🎮 **Título** | Luna cruza Ecuador |
| 👩‍💻 **Equipo y roles** | **Melany Lema** — proyecto individual: diseño de juego, programación, arte y audio |
| 🕹️ **Género** | Arcade casual 2D de "cruzar la calle" (hopper) con final narrativo |
| 👀 **Perspectiva** | Vista cenital 2D con scroll vertical |
| 🌐 **Plataforma** | Navegador web (PC y móvil), publicado en GitHub Pages |
| 🎛️ **Controles** | Teclado (flechas) y táctil (toque para avanzar, deslizar para girar) |
| 👥 **Público objetivo** | Jugadores casuales de 10 a 25 años; sesiones de 2 a 5 minutos; interés por la cultura ecuatoriana |
| 🎨 **Estilo visual** | Pixel art con escenarios por región |
| ⚙️ **Motor** | Phaser 3.80.1 (JavaScript, física Arcade) |
| ⏱️ **Partida completa** | 4 a 6 minutos (de 0 a 100 puntos) |

### ✨ Elevator pitch

> *Luna cruza Ecuador* es un arcade 2D de saltos por casillas en el que una perrita blanca recorre la Sierra, la Costa, la Amazonía y Galápagos esquivando buses, taxis, baches y una pantalla que sube sola, para reencontrarse con su familia.

---

<img src="assets/sec2.svg" alt="Sección 2" width="100%">

## 2. Pilares y experiencia (MDA)

### 🏛️ Tres pilares innegociables

| # | Pilar | Qué significa en la práctica |
|:---:|---|---|
| 1 | **Controles inmediatos** | Se entiende en 5 segundos: un salto es una casilla, con flechas o con un dedo. Ninguna mecánica nueva puede complicar este control. |
| 2 | **Ecuador como protagonista** | Cada decisión de contenido debe sentirse local: la Av. Simón Bolívar con buses y taxis, baches y obras, y las cuatro regiones del país como escenarios. |
| 3 | **Presión creciente con riesgo y recompensa** | Vehículos y pantalla se aceleran con el puntaje, y los huesitos están en las aceras, fuera de la ruta más corta, para tentar al jugador. |

### 💖 Estética (qué debe sentir el jugador)

| Emoción | Cómo se provoca |
|---|---|
| **Desafío y tensión** | Pasar entre vehículos cada vez más rápidos con la pantalla empujando desde abajo. |
| **Ternura y humor** | Luna es una perrita pixelada que se aplasta con cara de susto y usa gorros y bufandas. |
| **Descubrimiento** | Cambiar de región cada 25 puntos y ver qué aparece en el camino. |
| **Expresión** | Personalizar a Luna con skins ganadas jugando. |
| **Narrativa ligera** | Un objetivo emocional claro, encontrar a su familia, sin cinemáticas largas. |

### 🔗 Cadena MDA

| Mecánicas (reglas) | Dinámicas (comportamiento) | Estéticas (emoción) |
|---|---|---|
| Salto por casillas, vehículos con velocidad progresiva, pantalla que sube sola | El jugador lee patrones de tráfico y decide cuándo esperar y cuándo arriesgarse | Tensión y dominio |
| Huesitos en aceras y skins que se compran | Se desvía a recoger huesitos aunque arriesgue | Avaricia y expresión |
| Cambio de escenario cada 25 puntos | Anticipa nuevos peligros | Descubrimiento |

---

<img src="assets/sec3.svg" alt="Sección 3" width="100%">

## 3. Core loop y mecánicas

### 🔁 Bucle principal

<img src="assets/core-loop.svg" alt="Bucle principal: leer el tráfico, saltar y avanzar, recoger huesitos, subir de nivel y cambiar de región, fin de partida, gastar huesitos en skins" width="100%">

- **Segundo a segundo:** leer el tráfico → saltar → seguir subiendo antes de que la pantalla alcance a Luna.
- **Minuto a minuto:** recoger huesitos → subir de nivel y cambiar de región → llegar a 100 puntos o fallar → gastar huesitos en skins → nueva partida.

### 🎮 Tabla de mecánicas principales

| Mecánica | Input | Regla | Feedback al jugador |
|---|---|---|---|
| **Salto por casilla** | Flechas ← ↑ → ↓ / tocar (adelante) / deslizar (dirección) | Luna se mueve exactamente una casilla de 40 px. No puede salir por los lados ni bajar del borde inferior. Solo hay un salto activo a la vez. | Animación de 110 ms y sonido corto de salto. El HUD actualiza el puntaje al llegar a una fila nueva. |
| **Obstáculos fijos** | (automático) | Árboles, farolas y palmeras bloquean la casilla; hay que rodearlos. | El salto no ocurre; el obstáculo siempre es visible. |
| **Pantalla que sube sola** | (automático, desde el primer salto) | La cámara sube a 18 px/s y acelera 0.45 px/s por punto hasta 60 px/s. Si Luna queda bajo el borde inferior, se pierde. | Luna se acerca al borde; pantalla final "Te quedaste atrás". |
| **Vehículos con velocidad progresiva** | (automático) | Cada carril tiene un tipo de vehículo, una dirección y una velocidad base. Se multiplica por 0.5 al inicio y sube 0.025 por punto hasta 1.8 (a los 52 puntos). Al salir de pantalla reaparecen por el lado contrario. | Movimiento continuo; tamaño y color distinguen cada vehículo. |
| **Atropello** | (colisión) | Si el hitbox de Luna (20×20 px) toca un vehículo, la partida termina. | Luna se aplasta y se tiñe de rojo, suena un choque con claxon, vibra el dispositivo (si está activado) y aparece la pantalla de derrota. |
| **Baches** | (automático) | Aparecen en el 30 % de las calles abiertas (menos en Galápagos). Si Luna cae en uno, sus saltos pasan de 110 ms a 300 ms durante 3 s. | Mancha oscura visible, texto "¡Bache!", golpe sordo con vibración corta y Luna se tiñe de café. |
| **Vías cerradas (obras)** | (automático) | El 12 % de las calles salen con conos y sin vehículos: zona segura. | Cuatro conos naranja sobre el asfalto. |
| **Huesitos** | Tocarlos con Luna | Aparecen en el 35 % de las aceras. Suman al contador de la partida y a un total que se guarda entre sesiones. | Desaparece, suena una campanita y el HUD se actualiza. |
| **Armario de skins** | Botón "Skins" (antes del primer salto y en la pantalla final) | Se compran con huesitos acumulados y se equipan con un toque. Las compras persisten. | Tarjetas con precio, estado y mensaje de confirmación. |
| **Pausa y ajustes** | Botón ⏸ o tecla ESC / P | Congela vehículos, cámara y saltos. Permite continuar, activar o desactivar sonidos, música y vibración, y reiniciar. Los ajustes se guardan en el navegador. | Menú sobre fondo oscuro con botones SÍ / NO; al reanudar el juego sigue donde quedó. |
| **Continuar / reiniciar** | ESPACIO o toque | Cierra la historia inicial y reinicia desde la pantalla final. | Botones "Jugar otra vez" y "Skins". |

### 🏁 Victoria y derrota

| Resultado | Condición | Qué pasa después |
|---|---|---|
| 🏆 **Victoria** | Llegar a 100 puntos (final de Galápagos). | Pantalla "Luna encontró a su familia en Galápagos" con puntaje y huesitos. Se puede volver a jugar. |
| 💥 **Derrota por atropello** | Colisión con un vehículo o animal. | Pantalla final con puntaje y huesitos. Se conservan el total acumulado y las skins; el mapa se genera de nuevo. |
| ⬇️ **Derrota por pantalla** | Luna cae bajo el borde inferior. | Igual que la anterior, con otro mensaje. |

> No hay vidas: cada fallo termina la partida y lo que se conserva es el progreso meta (huesitos totales y skins).

---

<img src="assets/sec4.svg" alt="Sección 4" width="100%">

## 4. Narrativa, mundo y personajes

### 📖 Premisa y contexto

Luna es una perrita blanca que se quedó sola en Quito mientras su familia viajó de vacaciones a las islas Galápagos. Con su olfato sigue el rastro y decide cruzar todo el país para alcanzarlos.

El recorrido pasa por las cuatro regiones de Ecuador. Empieza en la Sierra, sobre la Av. Simón Bolívar, con tráfico pesado, baches y obras. Sigue por la Costa, con motos y palmeras, y por la Amazonía, con caminos de barro y selva, hasta terminar en la playa de Galápagos, donde la espera su familia. La historia se cuenta con una pantalla de inicio, carteles al entrar a cada región y mensajes de final; no hay cinemáticas.

### 🐶 Personaje principal

| Campo | Detalle |
|---|---|
| **Nombre** | Luna |
| **Rol** | Protagonista jugable |
| **Motivación** | Reencontrarse con su familia en Galápagos |
| **Habilidades** | Saltar una casilla en cualquiera de las cuatro direcciones; recoger huesitos |
| **Debilidades** | No atraviesa vehículos ni obstáculos; se ralentiza en los baches |

<img src="assets/skins.svg" alt="Las cinco skins de Luna" width="100%">

### 🚧 Enemigos y obstáculos móviles

El juego no tiene combate: los "enemigos" son vehículos y animales con patrones fijos y letales al contacto. Las velocidades son base y se multiplican por el factor de dificultad (0.5 a 1.8).

| Obstáculo | Dónde aparece | Comportamiento |
|---|---|---|
| 🚕 **Taxi amarillo** | Sierra y Costa | Pequeños, en grupos de 3 por carril; 140–230 px/s. Rápidos y frecuentes. |
| 🚗 **Carro rojo y blanco** | Sierra y Costa (blanco también en Amazonía) | Grupos de 3; 120–210 px/s. |
| 🏍️ **Moto** | Costa y Amazonía | Las más pequeñas y rápidas; grupos de 3; 200–300 px/s. |
| 🚌 **Bus azul y verde** | Sierra, Costa (azul) y Amazonía (verde) | Largos (120 px), 2 por carril; 70–120 px/s. Lentos, pero bloquean mucho espacio. |
| 🚚 **Camión blanco** | Sierra, Costa y Amazonía | Muy largo (104 px), 2 por carril; 60–110 px/s. |
| 🐢 **Tortuga gigante** | Galápagos | Grande y muy lenta; 2 por carril; 25–50 px/s. |
| 🦭 **Lobo marino** | Galápagos | Mediano; 3 por carril; 60–110 px/s. |

**Regla común:** todos los vehículos de un carril comparten dirección y velocidad, y reaparecen por el lado opuesto al salir de pantalla.

---

<img src="assets/sec5.svg" alt="Sección 5" width="100%">

## 5. Diseño de niveles y progresión

### 🗺️ Estructura

Un único recorrido continuo dividido en **4 escenarios** de 25 puntos cada uno, con filas generadas al azar. La partida termina a los 100 puntos.

| # | Escenario | Puntos | Objetivo | Identidad visual |
|:---:|---|:---:|---|---|
| 1 | **Sierra · Av. Simón Bolívar** | 0–24 | Aprender el ritmo del salto y leer el tráfico | Asfalto oscuro, aceras grises, árboles y farolas |
| 2 | **Costa** | 25–49 | Adaptarse a vehículos más rápidos (motos) | Aceras de arena y palmeras |
| 3 | **Amazonía** | 50–74 | Cruzar caminos de barro con tráfico pesado | Aceras verdes, calle café, árboles |
| 4 | **Galápagos** | 75–99 | Cruzar sin carros y esquivar animales lentos hasta la meta | Playa clara, tortugas y lobos marinos, sin baches |

### 📈 Curva de dificultad

| Tramo | Velocidad de vehículos | Pantalla que sube | Novedad |
|---|:---:|:---:|---|
| **0–10 pts** (nivel 1) | ×0.50 a ×0.75 | 18 a 22 px/s | Salto, vehículos básicos, baches y obras |
| **10–25 pts** (niveles 2–3) | ×0.75 a ×1.12 | 22 a 29 px/s | Tráfico mixto de buses, camiones y taxis |
| **25–50 pts** (Costa) | ×1.12 a ×1.75 | 29 a 40 px/s | Motos rápidas y palmeras |
| **50–75 pts** (Amazonía) | ×1.8 (tope a los 52 pts) | 40 a 52 px/s | Nuevo terreno de barro |
| **75–100 pts** (Galápagos) | ×1.8 | 52 a 60 px/s (tope a los 94 pts) | Animales lentos y grandes, sin baches |

La dificultad sube de forma continua con el puntaje; el único cambio brusco es el cambio de escenario.

### 🧩 Esquema de un tramo (greybox)

<img src="assets/nivel-sierra.svg" alt="Esquema de un tramo del escenario Sierra con inicio, aceras, obras, calles con motos, bus y taxis, baches, huesito y árboles" width="100%">

**Reglas de generación:** las primeras filas (hasta la fila 4) son siempre aceras seguras. Cada fila posterior tiene 55 % de ser calle. Las aceras tienen de 1 a 3 obstáculos fijos y 35 % de probabilidad de huesito.

---

<img src="assets/sec6.svg" alt="Sección 6" width="100%">

## 6. Arte, audio y UI/UX

### 🎨 Arte

- **Estilo:** pixel art. Luna es una matriz de 16×16 píxeles escalada ×2 (32×32 px). Vehículos, animales y decorado se dibujan por código con rectángulos y formas simples; el renderizado `pixelArt` mantiene los bordes nítidos.
- **Resolución lógica:** 480×720 px (12 columnas de 40 px), con ajuste automático a cualquier pantalla.

**Paleta dentro del juego**

| Color | Hex | Uso |
|---|---|---|
| Azul noche | `#0F172A` | Fondos de menús y pantalla de historia |
| Amarillo taxi | `#F6C90E` | Taxis y textos destacados |
| Azul bus | `#2F6FDB` | Buses y detalles de agua |
| Verde bus | `#2FB35A` | Buses y vegetación |
| Gris acera | `#969696` / `#A3A3A3` | Suelo de la Sierra |

**Identidad visual del proyecto** (colores de este documento)

<img src="assets/paleta.svg" alt="Paleta: c594aa, fdcae1, ffe5f0, 131313 y 050505" width="100%">

**Moodboard** *(insertar 2 o 3 imágenes antes de entregar)*

1. *Crossy Road* (Hipster Whale): saltos por casilla y mundo infinito por filas.
2. *Frogger* (Konami): el origen del género de cruzar tráfico.
3. Fotografías de la Av. Simón Bolívar (Quito), la Costa, la Amazonía y Galápagos: fuente de colores y objetos.

### 🔊 Audio

Todo el audio se genera por código con la Web Audio API (osciladores y ruido), sin archivos externos. Los navegadores bloquean el sonido hasta el primer toque, por eso la música empieza al cerrar la pantalla de historia.

**Música de fondo:** un bucle alegre y juguetón en Do mayor (Do – La menor – Fa – Sol) a 138 BPM, con melodía tipo chiptune, bajo, bombo, platillo suave y una campanita aguda por compás que da un toque de "estrellas". Busca transmitir aventura y ternura, nunca tristeza. Sigue sonando durante la pausa para que se note el efecto de activarla o desactivarla.

| Evento | Sonido |
|---|---|
| Salto | Pitido corto que sube de tono |
| Recoger huesito | Campanita de dos notas |
| Caer en bache | Golpe grave con ruido sordo |
| Atropello | Choque, ruido y claxon |
| Cambio de escenario | Arpegio ascendente de cuatro notas |
| Victoria | Fanfarria de siete notas |
| Quedarse atrás | Tono que desciende |
| Botones | Clic corto |
| Comprar skin / saldo insuficiente | Dos notas agudas / tono grave breve |

**Ajustes:** desde la pausa se activan o desactivan por separado los sonidos, la música y la vibración. La vibración funciona solo en dispositivos compatibles (por ejemplo, Android) y se usa en baches, huesitos, choques y la victoria.

### 🖥️ UI / HUD / UX

```
┌──────────────────────────────────┐
│ Puntos: 37   Nivel: 4       [⏸]  │
│ 🦴 5  (total: 41)                │
│ Costa                            │
│                                  │
│          (zona de juego)         │
└──────────────────────────────────┘
```

| Pantalla | Contenido |
|---|---|
| **Inicio e historia** | Título, premisa, controles y aviso de pausa. Se muestra una vez por sesión y se cierra con ESPACIO o toque. |
| **Botones superiores** | ⏸ siempre visible durante la partida; "Skins" aparece a su lado solo antes del primer salto. |
| **Banner de escenario** | Nombre de la región y frase corta, visibles unos 2 segundos al cambiar. |
| **Menú de pausa** | Continuar, sonidos SÍ/NO, música SÍ/NO, vibración SÍ/NO y reiniciar. Se abre con ⏸ o con ESC / P. |
| **Armario de skins** | Cinco skins con vista previa, precio, estado y saldo de huesitos. |
| **Pantalla final** | Mensaje de victoria o derrota, puntaje, huesitos y botones "Jugar otra vez" y "Skins". |

**UX móvil:** tocar para avanzar, deslizar para girar, botones de menú con texto grande y bloqueo del gesto de desplazamiento del navegador.

---

<img src="assets/sec7.svg" alt="Sección 7" width="100%">

## 7. Alcance técnico y plan de producción (MVP)

### 🛠️ Motor y herramientas

| Área | Herramienta |
|---|---|
| Motor | Phaser 3.80.1 (JavaScript, física Arcade, escalado FIT) |
| Código | Visual Studio Code con la extensión Live Server |
| Arte | Generado por código (matrices de píxeles y formas de Phaser Graphics); sin imágenes externas |
| Audio | Web Audio API (osciladores y ruido) generado por código; sin archivos de sonido |
| Guardado | `localStorage` del navegador: huesitos totales, skins y ajustes de sonido, música y vibración |
| Repositorio | GitHub, organización `2026B-Sof-Jueg-Gr3`: [enlace del repositorio] |
| Publicación | GitHub Pages: [enlace del juego] |
| Entrega | Canal de Teams de la asignatura |

### ✅ Matriz MoSCoW

| Prioridad | Característica | Estado |
|---|---|:---:|
| **Must have** | Salto por casilla con teclado y táctil | ✅ Hecho |
| **Must have** | Mundo aleatorio por filas con calles y aceras | ✅ Hecho |
| **Must have** | Vehículos con velocidad progresiva y colisión | ✅ Hecho |
| **Must have** | Pantalla que sube sola y derrota por alcance | ✅ Hecho |
| **Must have** | Condiciones de victoria y derrota con reinicio | ✅ Hecho |
| **Must have** | Pantalla de historia y HUD | ✅ Hecho |
| **Must have** | Publicación en GitHub Pages | ✅ Hecho |
| **Should have** | 4 escenarios con vehículos y colores propios | ✅ Hecho |
| **Should have** | Baches, obras, huesitos y armario de skins con guardado | ✅ Hecho |
| **Should have** | Efectos de sonido y música de fondo | ✅ Hecho |
| **Should have** | Menú de pausa con ajustes de sonidos, música y vibración | ✅ Hecho |
| **Could have** | Música distinta por región | ⏳ Pendiente |
| **Could have** | Clima (lluvia en la Amazonía) y animación de sprites | ⏳ Pendiente |
| **Could have** | Más skins y tabla de récords local | ⏳ Pendiente |
| **Won't have** (esta entrega) | Multijugador o ranking en línea | 🚫 Fuera de alcance |
| **Won't have** (esta entrega) | Editor de niveles o niveles diseñados a mano | 🚫 Fuera de alcance |
| **Won't have** (esta entrega) | Versión 3D o aplicación nativa | 🚫 Fuera de alcance |
| **Won't have** (esta entrega) | Monetización o compras reales | 🚫 Fuera de alcance |

### ⚠️ Riesgos y supuestos

- **Rendimiento:** el mundo se genera por filas y se eliminan los vehículos fuera de pantalla; en partidas muy largas podrían acumularse objetos de decoración.
- **Persistencia:** `localStorage` puede fallar en modo privado; el código lo maneja y el juego sigue funcionando sin guardado.
- **Audio y vibración:** los navegadores exigen un toque antes de reproducir sonido (el juego lo inicia al cerrar la historia). La vibración no existe en iOS Safari ni en la mayoría de computadores, y el menú lo avisa.
- **Balance:** velocidades y escenarios son valores iniciales y deben ajustarse con pruebas de jugadores.

---

<p align="center"><sub>🐾 Luna cruza Ecuador · GDD v1.2 · Melany Lema · noviembre de 2026</sub></p>
