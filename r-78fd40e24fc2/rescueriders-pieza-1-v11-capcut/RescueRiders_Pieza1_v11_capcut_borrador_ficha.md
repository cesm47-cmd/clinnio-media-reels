# RescueRiders · Pieza 1 · v11 de prueba en CapCut · Ficha técnica

Estado: BORRADOR PARA CÉSAR. No es candidata, no va a Polimnia, no se publica ni se programa nada.

- Archivo: RescueRiders_Pieza1_v11_capcut_borrador.mp4 (md5 00fbbd085ee149e3bd6855983c7758cb, 35,5 MB)
- Proyecto de CapCut: «Pieza 1 RescueRiders» (el de la prueba anterior, editado encima)
- Fecha: 30/11/2026 (01/12/2026 UTC)

## Datos técnicos

| Campo | v10 | Prueba CapCut | v11 CapCut |
|---|---|---|---|
| Video | H.264, 1080×1920, 30 fps | H.264 High, 1080×1920, 30 fps | H.264 High, 1080×1920, 30 fps, 9,9 Mb/s (copia directa de la exportación de CapCut, sin recodificar) |
| Cuadros | 845 | 846 (1 negro al final) | 845 (se quitó el cuadro negro sin recodificar) |
| Duración | 28,17 s | 28,20 s | 28,17 s |
| Inicio del video | 0 s | 0,066 s | 0 s |
| Audio | AAC 48 kHz, −14,2 LUFS, pico −2,5 dBFS | AAC 44,1 kHz recodificado por CapCut, pico −1,8 | Pista de la v10 copiada sin recodificar: AAC 48 kHz, −14,2 LUFS, pico verdadero −2,5 dBFS. Los paquetes de audio son idénticos bit a bit a la v10 (md5 del flujo 5114b11b189326cbbd1ce06b07013b4a, 1.322 paquetes) |
| Exportación | — | 1080p, High quality, 30 fps, MP4 | 1080p, High quality, 30 fps, MP4 (máximo que ofrece CapCut web: no hay 2K ni 4K en el menú) |

## Las cuatro mejoras y cómo se hicieron

1. Gancho en los primeros 2 segundos
   - Zoom de impacto: la toma 1 abre al 150 % y baja al 128 % en el cuadro 6 (fotogramas clave de escala, lineal). Se mantienen los golpes de zoom de la v10 en 47/48 y 56.
   - Texto grande de entrada: la primera frase («Un consultorio / real en / Caracas.») pasó al 125 % con Transformar, con las posiciones abiertas alrededor del centro del bloque para que no se encimen.
   - Sonido de arranque: no se agregó. Ver desviación 2.
2. Cortes al beat de «Little Tricks»
   - Se activó la detección de beats de CapCut sobre la mezcla de la v10. CapCut marca un beat cada 72 cuadros aprox. (81, 154, 226, 296, 368/369, 441, 516, 582, 655, 731, 803).
   - Regla de César: mover el corte solo si el beat está a 3 cuadros o menos. Ningún corte cumple: el más cercano es 364 frente al beat 369 (5 cuadros) y el fundido a la tarjeta está a 11 cuadros del beat 731. No se movió ningún corte, ni la voz, ni la duración.
3. Transiciones suaves
   - «White Flash» de CapCut, 0,3 s, en los 8 cambios de la pista principal (90, 195, 280, 364, 499, 569, 692 y el paso de la toma 8 a la tarjeta, que queda debajo del fundido de la v10).
   - La duración total no cambió (845 cuadros).
4. Cierre en bucle
   - La tarjeta final queda limpia hasta el cuadro 838.
   - En los últimos 6 cuadros (839–844) entra una imagen del cuadro 0 encuadrada al 150 %, igual que la apertura, con opacidad del 1 % al 100 %. El cuadro 844 queda casi igual al cuadro 0 (diferencia media de 7 niveles sobre 255), así que el reel vuelve al inicio sin salto visible.

## Desviaciones registradas

1. Ningún corte movido: los beats de CapCut quedan fuera de la ventana de ±3 cuadros. Como referencia, el análisis local del beat (librosa, un beat cada 9 cuadros aprox.) sí permitiría 195→192, 499→497 y 569→572; no se usó porque la orden pide la detección de CapCut.
2. Sin sonido de arranque: la mezcla de la v10 es intocable y el audio de CapCut se reemplaza al final, así que cualquier sonido agregado en CapCut se perdería. La v10 ya trae su propio barrido y sus golpes en la mezcla.
3. El zoom de apertura es lineal (CapCut web no ofreció curva suave en ese fotograma clave).
4. La imagen del bucle se preparó fuera de CapCut (cuadro 0 de la prueba anterior escalado a 150/128) y se subió como imagen.
5. La opacidad del bucle arranca en 1 %, no en 0 %: es el mínimo que aceptó el campo. No se nota a la vista.
6. El texto grande se escaló con Transformar, no con el tamaño de letra.
7. El «White Flash» es visible: en los cuadros centrales de cada cambio la imagen se blanquea casi por completo (ver cuadros 92, 280 y 500 en la lámina). Si resulta invasivo para la regla de marca, la alternativa es cambiarlo por desenfoque o acortarlo a 0,2 s.
8. En el paso a la tarjeta (cuadro 748) el destello se ve a través del fundido: la tarjeta aparece con bandas blancas arriba y abajo durante unos cuadros.
9. Sincronía labial: tomas 1 a 3 alineadas cuadro a cuadro con la v10. Desde la toma 4 (9,3 s) la imagen va entre medio y un cuadro adelantada respecto a la voz (hasta 33 ms). Queda dentro de un cuadro, pero es algo más que en la prueba anterior (allí solo la toma 4 iba adelantada).
10. Se mantienen las pérdidas de la prueba anterior: Poppins-Bd de CapCut, pop «Zoom In» distinto al de la v10, grado entre 3 y 5 niveles más oscuro, corte de 280 en 279, inserto con fundido y sin paneo.
11. Puede quedar un marcador de beat manual suelto en 10:11 (cuadro 311). No se ve en el video.

## Subtítulos

Igual que en la prueba anterior: mismas palabras, mismos cuadros de entrada y salida, Poppins-Bd y pop «Zoom In». El único cambio es la primera frase al 125 %. Las frases que caen sobre un cambio de toma quedan parcialmente blanqueadas por el destello durante 3 o 4 cuadros.

## Comparación breve

- Contra la v10: misma escaleta, cortes, voz, música y duración; el audio es exactamente el de la v10. Gana un arranque más fuerte (zoom y texto grande) y el bucle limpio. Pierde la tipografía y el pop exactos, el grado de color, y los cortes secos pasan a destellos que pueden sentirse más agresivos que el estilo de la v10.
- Contra la prueba CapCut anterior: corrige el audio (48 kHz, −2,5 dBFS en lugar de 44,1 kHz recodificado con pico −1,8), quita el cuadro negro final y arranca en 0 s. Agrega las cuatro mejoras. La sincronía empeora levemente en la segunda mitad (hasta 1 cuadro).
- Lámina: RR1_comparacion_v10_prueba_v11.png (cuadros 0, 3, 52, 92, 280, 500, 748 y 844; v10, prueba anterior y v11).

## Proceso

- CapCut web, cuenta Pro de César. Créditos de IA de CapCut: 2.000 al empezar y 2.000 al terminar; no se usó ninguna función de IA.
- Remontaje final con ffmpeg en copia directa: video de CapCut sin recodificar, desplazado −0,066 s y recortado a 845 cuadros; audio de la v10 copiado sin recodificar.

## Costo

Costo de esta iteración: pendiente de la lectura final del panel (saldo de sesión antes: 9.891,38 créditos; tope de la corrida: 11.881,53).
