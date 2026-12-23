# Proyecto Enigma

Juego cooperativo de palabras para dos personas que comparten un celular, inspirado en Código Secreto.

## Cómo se abre

Todo el juego está en `index.html`. Se abre con doble clic en cualquier navegador, sin instalar nada.

## Cómo se juega

1. **Iniciar partida.** Aparecen 12 palabras, en 3 columnas por 4 filas.
2. **Ver colores.** Una sola persona mira las 4 verdes y las 6 rojas.
3. **Elegir palabra.** Los colores se tapan y esa persona escribe una pista. Si quiere, marca un número del 1 al 4.
4. **Le toca al otro.** La otra persona toca las palabras. Con número, tiene esa cantidad de toques. Sin número, juega libre.
5. Cambian los papeles y aparecen palabras nuevas. Son 8 rondas.

Cada verde suma 1, cada roja resta 1 y las demás no cuentan. Los puntos son compartidos.

La ronda termina al encontrar las 4 verdes, al gastar los toques o al plantarse.

## Dónde se cambian las cosas

- **Palabras:** constante `BASE` en `index.html`, separadas por espacios. Un `_` vale como espacio dentro de una palabra. También se editan desde el botón "Cambiar palabras", pero esos cambios quedan solo en ese navegador.
- **Verdes, rojas y rondas:** constantes `GREEN`, `RED` y `ROUNDS`, justo debajo de la lista.
