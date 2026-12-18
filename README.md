# Ajedrez a medida
 
Página de ajedrez personalizable en un solo archivo (`index.html`), sin instalación ni dependencias.
 
## Qué incluye
 
- **Tablero de 4x4 a 20x20**, 8x8 por defecto.
- **Editor de posición**: arrastra y suelta piezas de los dos colores, o tócalas y luego toca casillas. Incluye un botón para la posición clásica, que se ajusta al tamaño del tablero.
- **Reglas completas**: jaque, jaque mate, ahogado, enroque, captura al paso, coronación y tablas (por triple repetición, por la regla de 50 jugadas y por material insuficiente). En tableros que no son 8x8 se ajustan solas.
- **Piezas propias**: defines si se desliza en línea recta o en diagonal (con alcance máximo), qué saltos hace, y le pones nombre y símbolo. Puedes tener hasta 8.
- **Dos modos de juego**: contra la computadora (Fácil, Medio o Difícil) o dos personas en el mismo equipo. Tú eliges si juegas con blancas o negras.
- **3 espacios para guardar diseños**: cada uno guarda el tablero, las piezas, el rival, tu color y la dificultad.
- **Durante la partida**: historial de jugadas, deshacer, movimientos posibles resaltados y sonidos.
- **Modo claro y oscuro**, y dos estilos de tablero: Torneo (verde y crema) y Salvia.
 
## Cómo usarla
 
Abre `index.html` en cualquier navegador moderno. No necesita servidor.
 
Los diseños y las piezas propias se guardan en el navegador (`localStorage`). Si borras los datos del navegador, se pierden.
 
## Paleta de colores
 
| Uso | Color |
| --- | --- |
| Fondo (60 %) | `#F4F6F4` gris salvia ultra claro |
| Secundario (30 %) | `#D8E0D8` verde niebla |
| Texto principal | `#4F6D5A` verde musgo medio |
| Acento (10 %) | `#5C7C66` verde eucalipto |



## Créditos

La idea y el diseño de esta página son de **diegonino246**: las reglas personalizadas, la paleta de colores, el estilo del tablero y las funciones que debía tener.

El código fue escrito por [Claude](https://claude.ai), el asistente de inteligencia artificial de Anthropic, a partir de esa idea.
 
