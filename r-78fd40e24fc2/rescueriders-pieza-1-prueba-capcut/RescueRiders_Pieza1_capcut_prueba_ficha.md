# RescueRiders Pieza 1 · Prueba CapCut · Ficha técnica y comparación con la v10

Estado: BORRADOR PARA CÉSAR. No es candidata y no va a Polimnia. No se publicó ni se programó nada.
Fecha de la corrida: 30/11/2026, de 22:27 a 00:45 UTC aprox. (unas 2 h 18 min, incluidas dos exportaciones).
Proyecto en CapCut web: «Pieza 1 RescueRiders», cuenta user9213810616856 (CapCut Pro).
Referencia y maestra de tiempos: RescueRiders_Pieza1_v10_borrador_duwu.mp4 (md5 0bd8a764ea3e5b5a9fedc26b1e1328e3).

## Archivo entregado

| Dato | Prueba CapCut | v10 |
|---|---|---|
| Archivo | RescueRiders_Pieza1_capcut_prueba.mp4 | RescueRiders_Pieza1_v10_borrador_duwu.mp4 |
| md5 | 664fdf0f664359dffed44c15c4f86fc3 | 0bd8a764ea3e5b5a9fedc26b1e1328e3 |
| Exportación | CapCut web: 1080p, «High quality», 30 fps, MP4 (máximo que ofrece el plan Pro) | ffmpeg (libx264) |
| Video | H.264 High, 1080×1920, yuv420p, 30 fps, 7,93 Mb/s | H.264, 1080×1920, 30 fps, ≈8,36 Mb/s |
| Cuadros | 846 (845 de contenido + 1 cuadro negro al final) | 845 |
| Duración del contenedor | 28,27 s | 28,17 s |
| Audio | AAC LC, 44,1 kHz, estéreo, 128 kb/s | AAC, 48 kHz |
| Sonoridad integrada | −14,2 LUFS | −14,2 LUFS |
| Pico verdadero | −1,8 dBFS | −2,5 dBFS |
| LRA | 2,7 LU | 2,6 LU |
| Marca de agua | no | no |

## Comparación punto por punto

| Punto | Resultado | Cómo se midió |
|---|---|---|
| Sincronía labial | Dentro de un cuadro en todas las tomas con voz. El video del archivo empieza 66 ms después del audio y el audio sale 46,5 ms más tarde que en la v10, así que la imagen queda unos 20 ms (0,6 cuadros) detrás de la voz. En el tramo 181151 (16,7–19,0 s) el contenido coincide cuadro a cuadro con la v10: el error neto es de unos 20 ms, menor a un cuadro. En la toma de 9,3–12,1 s la imagen va 1 cuadro adelantada (neto −13 ms). | Correlación cruzada del audio contra la v10 y búsqueda del cuadro de la v10 más parecido a cada cuadro de CapCut en la zona de la cara |
| Cortes | 8 de 9 cortes caen en el mismo cuadro que en la v10 (48, 90, 195, 364, 499, 569, 692 y el fundido). El corte de 280 quedó en 279: CapCut ubica los clips con fracciones de cuadro y el recorte manual no cae exacto. La voz no se movió. | Detección de cortes en los dos archivos |
| Tiempos de subtítulos | Cada palabra entra en su cuadro de la escaleta y cada frase sale en su cuadro de cierre. Como el «Zoom In» de CapCut crece desde cero, la palabra se ve apenas un cuadro después (ver cuadros 300 y 610 en la lámina). Salida con fundido de 0,1 s (3 cuadros). | Posición de cada clip de texto en la línea de tiempo y lámina de comparación |
| Grado | Mismo tono cálido (diferencia R−B igual a la v10, ±1 nivel), pero entre 3 y 5 niveles de luma más oscuro en todas las tomas. La tarjeta final no lleva grado, aunque sale 3 niveles más baja en verde por la recodificación. | Promedio RGB por tramo, sin 3 cuadros de borde |
| Niveles de audio | −14,2 LUFS, igual que la v10. El pico verdadero sube de −2,5 a −1,8 dBFS porque CapCut recodifica a AAC a 44,1 kHz; no se puede fijar el pico en la exportación. | ebur128 de ffmpeg |
| Calidad de exportación | 1080p es el máximo; no hay 2K/4K para este proyecto. Bitrate 7,9 Mb/s frente a 8,4 Mb/s de la v10. Visualmente equivalente en la lámina. | ffprobe |
| Tiempo empleado | Unas 2 h 18 min de corrida, más el tiempo de preparación de tomas y del acceso de sesiones anteriores. Equivale a varias corridas de la v10, que se reproducen con un script en minutos. | Reloj de la sesión |
| Costo en créditos | Sin dato: no puedo leer el panel de uso. César lo calcula como saldo antes menos saldo después en Configuración → Uso y créditos (100 créditos = USD 1). No se usaron los créditos de IA de CapCut (siguen en 2.000). | Panel de uso de Perplexity y contador de CapCut |

## Desviaciones frente a la especificación

1. Encuadre, recorte, velocidad por toma y el desfase de 63 cuadros del tramo 181151 vienen de las tomas limpias de la v10, preparadas fuera de CapCut. La interfaz de CapCut web no permite el recorte afín ni la velocidad por toma de la v10. No se subieron los brutos 4K.
2. Los zooms de golpe usan fotogramas clave lineales con valores enteros, no con curva suave.
3. El fundido a la tarjeta es una imagen fija de la tarjeta encima del video con opacidad animada.
4. Inserto del consultorio (40 cuadros): entra con fundido en lugar del pop y no tiene paneo. La máscara y la posición son aproximadas. El marco y la imagen fija de la tarjeta se prepararon fuera de CapCut.
5. Las curvas de CapCut no permiten proteger la piel.
6. Los fundidos de 12 ms, los pops y los whooshes vienen ya en la mezcla de la v10; no se agregaron efectos de sonido aparte en CapCut.
7. Subtítulos:
   - CapCut no tiene Poppins ExtraBold; se usó Poppins Bold.
   - El pop es el «Zoom In» de 0,2 s de CapCut: crece desde pequeño, en lugar de encogerse de 1,35 a 1,0 como en la v10.
   - La salida es el fundido de 0,1 s de CapCut; la v10 usa 3 cuadros.
   - Tamaños, borde y sombra son los más cercanos que permiten los controles de CapCut.
8. Un cuadro negro extra al final (cuadro 846), que agrega CapCut en la exportación.
9. El corte de 280 cae en 279, y esa toma va 1 cuadro adelantada.
10. Pico verdadero de −1,8 dBFS en lugar de −2,5 dBFS, y audio a 44,1 kHz en lugar de 48 kHz.
11. Imagen entre 3 y 5 niveles más oscura que la v10.
12. La primera exportación se descartó y no se entrega: tenía la toma de 9,3 s un cuadro larga, todo lo siguiente un cuadro tarde y un cuadro oscuro antes de la tarjeta. Se corrigió en CapCut y se volvió a exportar.

## Lectura para César

CapCut web llega cerca de la v10, pero no la mejora:
- Iguala tiempos y niveles dentro de un cuadro.
- Agrega pequeñas pérdidas: Poppins Bold, pop distinto, pico más alto, un cuadro negro y un corte corrido un cuadro.
- Lo que hace bien el flujo de la v10 (recorte, velocidad, zoom suave, protección de piel) depende de preparación externa.
- Cada cambio exige rehacerlo a mano en la interfaz.

Lámina de comparación: RR1_comparacion_v10_vs_capcut.png (16 cuadros, v10 a la izquierda y CapCut a la derecha).

Costo de esta iteración: sin dato créditos (≈ USD sin dato). Cálculo: saldo antes menos saldo después en Configuración → Uso y créditos; 100 créditos = USD 1.
