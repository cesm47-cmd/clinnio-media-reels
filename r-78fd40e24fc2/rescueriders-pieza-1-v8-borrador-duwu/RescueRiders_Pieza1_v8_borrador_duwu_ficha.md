# RescueRiders · Pieza 1 · Borrador estilo Duwu v8

Estado: BORRADOR para César. No es candidata y no pasa a Polimnia hasta que César la revise y declare la candidata. No se publica ni se programa. Post en colaboración con RescueRiders.
Fecha: 30/11/2026. Base: la imagen limpia de la v6/v7, desde los brutos de Drive («RescueRiders 1»), con los dos arreglos que pidió César sobre la v7.

## Arreglo 1: subtítulos agrupados y centrados

- Cada frase va junta en un solo grupo centrado, arriba al centro o abajo al centro. Ninguna frase se parte entre arriba y abajo, y no hay palabras sueltas a los lados.
- Se mantiene el resto de la capa:
  - entrada palabra por palabra sincronizada con la voz;
  - Poppins ExtraBold crema #F0EED6 con borde verde #344C4C y sombra suave, sin paneles;
  - una palabra clave por frase en amarillo #E3C16F;
  - un pop en cada palabra y un whoosh en cada corte.

| Texto | Posición | Líneas | Palabra clave |
|---|---|---|---|
| Un consultorio real en Caracas. | abajo al centro | Un consultorio / real en / Caracas. | Caracas. |
| Sala de espera. | arriba al centro | Sala de espera. | espera. |
| Recepción y sala de espera. | abajo al centro | Recepción y / sala de espera. | Recepción |
| Sala de tratamiento. | abajo al centro | Sala de / tratamiento. | tratamiento. |
| Espacios clínicos de distintas especialidades. | arriba al centro | Espacios clínicos / de distintas / especialidades. | especialidades. |
| Muy pronto, por horas con Clinnio. | abajo al centro | Muy pronto, / por horas / con Clinnio. | Clinnio. |
| Únete a la lista de espera: enlace en la bio. | abajo al centro | Únete a la lista / de espera: / enlace en la bio. | lista |

## Arreglo 2: sincronía labial

La pista de audio no se movió: tiene 0 ms de desfase frente a la V-192, y la correlación entre ambas pistas, sin los efectos, es de 0,999. Se corrigió solo la imagen.

Método:
1. Cada frase de la voz de la V-192 se ubicó en el audio de cámara de su toma bruta, por correlación cruzada. Todas las coincidencias dan entre 0,71 y 0,88, salvo la frase «Únete a la lista de espera», con 0,57; la siguiente mejor toma nunca pasa de 0,20.
2. Con eso se comparó el instante de la toma que muestra la imagen con el instante en que se grabó esa voz. Se descontó el inicio del audio de cada archivo, entre 10 y 102 ms.
3. Donde hacía falta se revisó la boca cuadro a cuadro, en recortes de la cara tomados del bruto 4K junto a la energía de la voz.

| Tramo | Toma | Imagen frente a voz, v7 | v8 |
|---|---|---|---|
| 0–3,2 s, apertura | 175731 | 18 ms | sin cambio |
| 6,7–10,3 s, recepción | 180323 | 1 ms | sin cambio |
| 10,3–14,2 s, sala de tratamiento | 180817 | 17 ms | sin cambio |
| 14,2–18,7 s | 180903 | sin voz ni persona en cámara | sin cambio |
| 18,7–21,8 s, espacios clínicos | 181151 | 2,12 s (63 cuadros) | corregido, menos de 1 cuadro |
| 21,8–26,2 s, cierre | 181501 | 17 ms | sin cambio |
| 26,2–28,3 s, «enlace en la bio» | 181644 | 14 ms | sin cambio |

- De 9 a 12 s, la imagen es la misma toma y el mismo instante en que se grabó la voz:
  - recepción, toma 180323: 1 ms;
  - sala de tratamiento, toma 180817: 17 ms.
  - En los recortes cuadro a cuadro, la boca se abre con cada palabra y se cierra entre 10,1 y 10,3 s, cuando la voz termina. La toma de recepción 180611 es otra repetición, con otro ritmo: usarla rompería la sincronía con la voz fija.
- De 13 a 18 s no hay voz. Después de «completa y profesional», que termina en 13,0 s, la imagen muestra la sala sin Eutiquio hablando. No hay sincronía que corregir.
- De 19 a 22 s estaba el desfase real. La imagen mostraba un momento de la toma 181151 2,1 s anterior a «Y espacios clínicos de distintas especialidades». En la v8 el plano empieza 63 cuadros más tarde en la toma, justo donde él lo dice. El corte sigue en el mismo cuadro y el encuadre es fijo, igual al promedio del de la V-192 (1,34x). En los recortes, la boca empieza a moverse en el cuadro 585, con la voz, y acompaña la frase hasta el corte.

## Intacto

- La música «Little Tricks» y la voz real de Eutiquio, incluidas «Muy pronto podrás atender aquí» y «completa y profesional».
- Los cortes, la duración y los zooms.
- Eutiquio cerca de cámara al abrir y al cerrar.
- El inserto del consultorio.
- Los 7 textos, palabra por palabra, sin cambiar una palabra.
- La tarjeta final.

## Ficha técnica

- Archivo: RescueRiders_Pieza1_v8_borrador_duwu.mp4, md5 6748f0a8c5d4ac80b97b60725a6fd728.
- Video: 1080×1920, H.264, 30 fps, 945 cuadros, 31,5 s.
- Audio: AAC, 48 kHz, estéreo, 192 kbps.
- Sonoridad integrada: −14,5 LUFS.
- Pico verdadero: −2,6 dBFS.
- LRA: 3,2 LU.
- Efectos: la mediana queda 29 dB por debajo de la mezcla y el máximo, 4,6 dB por debajo (un whoosh de corte). No tapan la voz.
- Scripts:
  - extraer.py: cuadros limpios, con el plano 563 corregido;
  - seg.py: silueta, usada para ubicar la cara;
  - duwu_p1_v8.py: composición;
  - sfx_p1.py: efectos.
- Evidencia:
  - brutos_whisper.json y palabras_whisper.json: transcripción por palabra;
  - boca_recepcion.jpg y boca_espacios_v8.jpg: boca cuadro a cuadro;
  - sync_9_12.jpg: cuadros de 9 a 12 s con la palabra que suena.

## Para que César decida

- Si en la v8 todavía nota un desfase entre 9 y 12 s, conviene que diga el segundo exacto y qué palabra no calza, para revisarlo contra la toma. La medición da ese tramo en sincronía.
- Las autorizaciones pendientes de la Pieza 1 (D-107 y D-109) siguen igual.
