# RescueRiders · Pieza 1 · Borrador estilo Duwu v9

Estado: BORRADOR para César. No es candidata y no pasa a Polimnia hasta que César la revise y declare la candidata. No se publica ni se programa. Post en colaboración con RescueRiders.
Fecha: 30/11/2026. Base: la v8 (imagen limpia desde los brutos de Drive «RescueRiders 1»), con los dos ajustes que pidió César.

## Ajuste 1: color más cálido

- Grado cálido sutil sobre todo el video de cámara: una curva suave por canal que sube el rojo y baja el azul en los medios tonos, unos 5 niveles de 255 como máximo, con el verde casi igual.
- La curva vale cero en el negro y en el blanco. En los blancos el cambio es de 1 nivel, así que no se queman ni amarillean. La piel gana algo de calidez sin cambiar de tono.
- El grado va debajo de la capa de textos. Los subtítulos conservan sus colores exactos: crema #F0EED6, borde verde #344C4C y amarillo #E3C16F.
- La tarjeta final y el marco del inserto son gráfica de marca y no llevan grado. En el fundido hacia la tarjeta, solo la parte de cámara va con el grado.
- Comparación v8 frente a v9: grado_v8_v9.jpg.

## Ajuste 2: recorte de cuadros muertos

Se revisó cada toma con la energía de la voz en su audio bruto y con los cuadros. Solo se quitaron cuadros sin voz en que Eutiquio se prepara antes de hablar o sigue en cámara después de terminar. Cada corte saca imagen y audio juntos, con un fundido de 12 ms en cada unión, y ninguno toca una palabra. Los planos sin Eutiquio hablando, la sala de espera y la sala con el inserto, quedan enteros.

| Toma | Cuadros quitados (numeración de la v8) | Qué pasaba | Margen que queda |
|---|---|---|---|
| Apertura, 175731 | 91–96 (0,20 s) | ya terminó «te lo muestro por dentro» y sigue gesticulando | la voz termina en el cuadro 90 |
| Recepción, 180323 | 202–218 (0,57 s) | se arremanga antes de hablar | el plano empieza 2 cuadros antes de «Recepción» |
| Recepción, 180323 | 304–308 (0,17 s) | terminó «para recibir pacientes» | 2 cuadros después de la voz |
| Sala de tratamiento, 180817 | 393–427 (1,17 s) | terminó «completa y profesional» y sale de cuadro | 6 cuadros de cola |
| Espacios clínicos, 181151 | 563–578 (0,53 s) | sentado, quieto, antes de hablar | el plano empieza 2 cuadros antes de la voz |
| Espacios clínicos, 181151 | 649–654 (0,20 s) | terminó «especialidades» | 2 cuadros de cola |
| Cierre, 181501, hacia los 26 s | 778–785 (0,27 s) | termina «lista de espera» y mira a cámara | se corta justo cuando deja de hablar |
| «Enlace en la bio», 181644 | 813–819 (0,23 s) | terminó de hablar y sonríe a cámara | 2 cuadros de cola; el fundido a la tarjeta queda igual |

Total: 100 cuadros, 3,33 s. La duración pasa de 31,5 s (945 cuadros) a 28,17 s (845 cuadros).

Después del recorte se recalcularon todos los tiempos a la nueva numeración: entrada de cada palabra, inicio y fin de cada frase, cortes y su zoom de golpe, acercamiento del cierre, inserto, whoosh y pop. Cada cuadro de imagen sigue unido al mismo instante de audio que en la v8, así que la sincronía labial no cambia, incluida la corrección de 18,7 a 21,8 s de la v8, que ahora cae entre 16,7 y 19,0 s.

Entrada de las palabras en la v9, en cuadros: 23, 25, 38, 44, 49 / 102, 108, 114 / 199, 214, 222, 227, 231 / 295, 301, 307 / 506, 517, 530, 536, 551 / 573, 578, 611, 617, 625, 638 / 659, 667, 674, 676, 682, 688, 695, 703, 708, 711.

## Intacto

- La capa de subtítulos agrupados y centrados de la v8, con los 7 textos palabra por palabra sin cambiar una palabra.
- La corrección de sincronía del plano de espacios clínicos.
- «Little Tricks» y la voz real de Eutiquio. Solo se quitaron los tramos sin voz de arriba; en esas uniones la música salta junto con el corte de imagen y el whoosh.
- Los zooms, el inserto del consultorio (40 cuadros, igual que antes) y la tarjeta final con su duración (fundido de 29 cuadros y tarjeta fija de 97 cuadros, 4,2 s en total).

## Ficha técnica

- Archivo: RescueRiders_Pieza1_v9_borrador_duwu.mp4, md5 fadc39503f249e0273567e70acfba64d.
- Video: 1080×1920, H.264, 30 fps, 845 cuadros, 28,17 s.
- Audio: AAC, 48 kHz, estéreo, 192 kbps.
- Sonoridad integrada: −14,2 LUFS (v8: −14,5).
- Pico verdadero: −2,5 dBFS.
- LRA: 2,6 LU.
- Scripts:
  - duwu_p1_v9.py: composición, grado y nueva numeración;
  - audio_v9.py: recorte de la pista;
  - sfx_p1_v9.py: efectos.
- Evidencia: grado_v8_v9.jpg y hoja_contacto_v9.jpg.

## Para que César decida

- Si prefiere conservar la salida de Eutiquio del plano de tratamiento (1,2 s), se devuelve sin tocar el resto.
- Las autorizaciones pendientes de la Pieza 1 (D-107 y D-109) siguen igual.
