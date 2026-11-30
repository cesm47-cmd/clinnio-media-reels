# RescueRiders · Pieza 1 · Borrador estilo Duwu v10

Estado: BORRADOR para César. No es candidata y no pasa a Polimnia hasta que César la revise y declare la candidata. No se publica ni se programa. Post en colaboración con RescueRiders.
Fecha: 30/11/2026. Base: la v9, con un solo cambio que pidió César: más calidez.

## Único cambio: grado cálido más fuerte

El grado de la v9 movía como máximo 5 niveles de 255 en los medios tonos y casi no se notaba. El de la v10 es claramente más cálido.

| Zona | v9 | v10 |
|---|---|---|
| Medios tonos, rojo | +5 | +14 |
| Medios tonos, verde | +1 | +2,5 |
| Medios tonos, azul | −5 | −13 |
| Altas luces, rojo | casi 0 | +4 (máximo hacia el 80 % de brillo) |
| Blanco puro, azul | 0 | −3 |
| Negro | 0 | 0 |

Medido sobre cuadros reales de la pieza: en los medios tonos el rojo sube unos 14 niveles y el azul baja unos 12. En los blancos (brillo mayor de 230) el rojo sube 4 y el azul baja 4,6, y el verde no cambia.

Cuidados:
- Piel: en los tonos de piel el grado se aplica a la mitad, para que no se vaya a naranja. En la cara de Eutiquio el tono pasa de 16° a 22° y la saturación de 78 a 100 (de 255). Se ve más cálida, sigue natural y no se vuelve naranja.
- Blancos: toman un calor suave sin amarillear. El verde no se toca, así que no se ensucian, y el negro no se mueve.
- Subtítulos: el grado va debajo de la capa de textos, que conserva sus colores exactos (crema #F0EED6, borde verde #344C4C y amarillo #E3C16F).
- La tarjeta final y el marco del inserto siguen sin grado, como en la v9.
- Comparación v9 frente a v10: grado_v9_v10.jpg, con seis cuadros de la pieza. Recortes de piel: piel_v9_v10.jpg.

## Recorte de cuadros muertos (igual que la v9)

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

- Todo lo de la v9: los recortes de cuadros muertos y la duración de 28,17 s.
- La capa de subtítulos agrupados y centrados, con los 7 textos palabra por palabra.
- La corrección de sincronía.
- «Little Tricks» y la voz real de Eutiquio (la misma pista y los mismos efectos de la v9).
- Los zooms, el inserto del consultorio y la tarjeta final.

## Ficha técnica

- Archivo: RescueRiders_Pieza1_v10_borrador_duwu.mp4, md5 0bd8a764ea3e5b5a9fedc26b1e1328e3.
- Video: 1080×1920, H.264, 30 fps, 845 cuadros, 28,17 s.
- Audio: AAC, 48 kHz, estéreo, 192 kbps.
- Sonoridad integrada: −14,2 LUFS.
- Pico verdadero: −2,5 dBFS.
- LRA: 2,6 LU.
- Scripts:
  - duwu_p1_v10.py: composición y grado nuevo;
  - audio_v9.py y sfx_p1_v9.py: pista y efectos, sin cambios.
- Evidencia: grado_v9_v10.jpg y piel_v9_v10.jpg.

## Para que César decida

- Si la quiere un punto más o menos cálida, se ajusta solo la intensidad del grado sin tocar el resto.
- Las autorizaciones pendientes de la Pieza 1 (D-107 y D-109) siguen igual.
