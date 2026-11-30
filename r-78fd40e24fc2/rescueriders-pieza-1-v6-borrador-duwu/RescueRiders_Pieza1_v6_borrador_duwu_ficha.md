# RescueRiders · Pieza 1 · Borrador con capa de estilo Duwu v6

Estado: BORRADOR para César. No es candidata y no pasa a Polimnia hasta que César la revise y declare la candidata. No se publica ni se programa. Post en colaboración con RescueRiders.
Fecha: 29/11/2026. Corrige la v5 por indicación de César: textos sin fondo ni panel.

## De dónde sale

- Imagen reconstruida desde los brutos limpios de Drive (carpeta «RescueRiders 1», 15 clips 4K a 59 fps), no desde la V-192. Por eso ya no hay subtítulos quemados.
- Cada plano está alineado al cuadro exacto de la V-192, con su mismo encuadre y color:

| Cuadros V-192 | Clip bruto | Encuadre |
|---|---|---|
| 1–96 | 20261128_175731 | recorte fijo, el mismo de la V-192 (Eutiquio sentado) |
| 97–201 | 20261128_180145 | cuadro completo |
| 202–308 | 20261128_180323 | cuadro completo |
| 309–427 | 20261128_180817 | cuadro completo |
| 428–562 | 20261128_180903 | cuadro completo |
| 563–654 | 20261128_181151 | recorte 1,34x con desplazamiento interpolado (cámara en mano) |
| 655–785 | 20261128_181501 | recorte fijo 1,18x |
| 786–848 | 20261128_181644 | cuadro completo |

- El color reproduce el de la V-192 con una ganancia por canal medida contra ella.
- El audio es la pista de la V-192 tal cual: la música y la voz no se tocan.

## Qué cambia frente a la v5

1. Sin panel ni caja. Los textos van en el plano del video, detrás de Eutiquio: él está recortado por delante y las palabras se leen en los espacios alrededor de su cuerpo.
2. La legibilidad sale de lo siguiente:
   - el tamaño, de 90 a 250 px;
   - Poppins ExtraBold;
   - un color de la paleta por palabra (#DFDFC3, #E3C16F, #8BBEBF, #C4BBDD, #E5AB92, #A9BE9B, #344C4C);
   - un borde fino verde oscuro, o crema en las palabras verdes;
   - una sombra suave.
3. La posición de cada bloque se eligió midiendo la silueta de Eutiquio en todo el plano. Ninguna palabra queda tapada más de un 30 %, y cada bloque cruza su silueta lo justo para verse detrás de él.
4. El inserto del consultorio baja a la mitad inferior para no tapar «Sala de tratamiento.».

## Se mantiene de la capa Duwu

- Zoom de golpe en los 6 cortes: de 1,10 a 1,00 en 0,27 s.
- Eutiquio cerca de cámara al abrir (1,28x) y al cerrar (1,15x).
- El inserto del consultorio, de 16,5 a 17,8 s.
- Los efectos cortos: un «whoosh» en cortes, zooms e inserto y un «pop» suave por palabra. Son sintetizados para esta pieza, sin bancos de terceros.

## Intacto

- La música «Little Tricks» y la voz real de Eutiquio, con la mezcla de la V-192.
- Las frases «Muy pronto podrás atender aquí» y «completa y profesional».
- Los cortes y la duración.
- Los 7 textos sin cambiar una palabra:
  1. Un consultorio real en Caracas.
  2. Sala de espera.
  3. Recepción y sala de espera.
  4. Sala de tratamiento.
  5. Espacios clínicos de distintas especialidades.
  6. Muy pronto, por horas con Clinnio.
  7. Únete a la lista de espera: enlace en la bio.
- El cierre con el asterisco, «Muy pronto en Caracas.» y «Lista de espera: enlace en la bio.».

## Ficha técnica

- Archivo: RescueRiders_Pieza1_v6_borrador_duwu.mp4, md5 8a202c7d029dc6f238d65e9db07cf8ff.
- Video: 1080×1920, H.264, 30 fps, 945 cuadros, 31,5 s.
- Audio: AAC, 48 kHz, estéreo, 192 kbps.
- Sonoridad integrada: −14,5 LUFS (igual que la V-192).
- Pico verdadero: −2,7 dBFS.
- LRA: 3,2 LU.
- Efectos: la mediana queda 23 dB por debajo de la mezcla y el máximo, 4,5 dB por debajo. No tapan la voz.
- Scripts:
  - extraer.py: cuadros limpios desde los brutos;
  - seg.py: silueta de Eutiquio;
  - duwu_p1_v6.py: composición;
  - sfx_p1.py: efectos.
- Los tiempos de los eventos están en eventos.json.

## Para que César decida

- En el primer plano, con Eutiquio sentado al centro y muy cerca, el bloque «Un consultorio real en Caracas.» queda en 100 px a la izquierda. Es el tamaño más grande que se lee completo sin tapar su cara.
- En «Muy pronto, por horas con Clinnio.», la cabeza de Eutiquio cruza parte de «Clinnio.» en algunos cuadros, porque se mueve. La palabra se lee.
- La transición al cierre se reconstruyó mezclando el plano limpio con el cierre de la V-192, con la misma curva.
- Las autorizaciones pendientes de la Pieza 1 (D-107 y D-109) siguen igual.
