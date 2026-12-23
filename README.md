# Proyecto Enigma

Juego cooperativo de palabras para dos personas que comparten un celular, inspirado en Código Secreto.

## Cómo se abre

Todo el juego está en `index.html`. Se abre con doble clic en cualquier navegador, sin instalar nada.

## Cómo se juega

Son dos partidas a la vez: cada persona tiene su propio tablero de 12 palabras (3 columnas por 4 filas), con 4 verdes y 6 rojas.

1. **Iniciar partida.** Empieza el tablero 1.
2. **Ver colores.** Quien da la pista mira los colores de su tablero a solas.
3. **Elegir palabra.** Los colores se tapan y esa persona escribe una pista. Si quiere, marca un número del 1 al 4.
4. **Le toca al otro.** La otra persona toca palabras, que quedan oscuras y se pueden soltar con otro toque. Con número, puede elegir hasta esa cantidad. Sin número, elige libre. Los colores se revelan recién con **Aceptar**.
5. **Ir al otro tablero.** Quien acaba de adivinar ahora da la pista de su tablero, y así se van alternando.

Lo descubierto queda a la vista en los turnos siguientes, y nunca se muestra el resto. Un tablero cambia de palabras solo cuando se encuentran sus 4 verdes; el otro sigue como estaba.

Cada verde suma 1, cada roja resta 1 y las demás no cuentan. Los puntos son compartidos. No hay límite de turnos: se cierra con "Terminar partida".

## Dónde se cambian las cosas

- **Palabras:** constante `BASE` en `index.html`, separadas por espacios. Un `_` vale como espacio dentro de una palabra. También se editan desde el botón "Cambiar palabras", pero esos cambios quedan solo en ese navegador.
- **Verdes y rojas:** constantes `GREEN` y `RED`, justo debajo de la lista.
