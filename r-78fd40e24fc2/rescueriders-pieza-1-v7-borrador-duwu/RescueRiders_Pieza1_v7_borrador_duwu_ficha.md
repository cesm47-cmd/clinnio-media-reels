# RescueRiders · Pieza 1 · Borrador estilo Duwu v7

Estado: BORRADOR para César. No es candidata y no pasa a Polimnia hasta que César la revise y declare la candidata. No se publica ni se programa. Post en colaboración con RescueRiders.
Fecha: 30/11/2026. Base: la imagen limpia de la v6, reconstruida desde los brutos de Drive («RescueRiders 1»), sin subtítulos quemados. Esta versión reemplaza la colocación de textos detrás de Eutiquio de la v6.

## Qué cambia: textos como la referencia

1. Palabra por palabra, sincronizadas con la voz:
   - Cada palabra entra con un golpe corto (de 1,35x a 1,0x en 0,17 s) en el cuadro en que Eutiquio la dice.
   - Los tiempos salen de un reconocimiento de voz palabra por palabra (faster-whisper) sobre la pista de la V-192.
2. Tipografía y color:
   - Poppins ExtraBold, sin paneles ni fondos.
   - Texto crema #F0EED6 con borde verde #344C4C y una sombra suave.
   - Una palabra clave por frase en amarillo #E3C16F, un 25 % más grande, sin itálicas ni otra tipografía.
3. Reparto por el cuadro, por delante de Eutiquio y rodeándolo sin tapar su cara:
   - posiciones: arriba al centro, arriba a un lado, a un costado y abajo al centro;
   - en cada frase quedan visibles dos, tres o cuatro grupos a la vez.

| Texto | Grupos y posición | Palabra clave |
|---|---|---|
| Un consultorio real en Caracas. | «Un consultorio» arriba al centro · «real en» al costado · «Caracas.» abajo al centro | Caracas. |
| Sala de espera. | «Sala de» arriba a un lado · «espera.» abajo al centro | espera. |
| Recepción y sala de espera. | «Recepción» arriba al centro · «y sala» al costado · «de espera.» abajo al centro | Recepción |
| Sala de tratamiento. | «Sala de» arriba al centro · «tratamiento.» abajo al centro | tratamiento. |
| Espacios clínicos de distintas especialidades. | «Espacios clínicos» arriba al centro · «de distintas» arriba a un lado · «especialidades.» abajo al centro | especialidades. |
| Muy pronto, por horas con Clinnio. | «Muy pronto,» arriba al centro · «por horas» al costado · «con Clinnio.» abajo al centro | Clinnio. |
| Únete a la lista de espera: enlace en la bio. | «Únete a la» arriba al centro · «lista de» a un costado · «espera:» al otro costado · «enlace en la bio.» abajo al centro | lista |

4. El inserto del consultorio sube al centro del cuadro, para dejar libres los textos de arriba y de abajo.

## Efectos de sonido

- Un «pop» corto en la entrada de cada palabra (37) y un «whoosh» en cada corte, zoom e inserto.
- Son sintetizados para esta pieza, sin bancos de terceros, y se suman sobre la mezcla de la V-192 sin tocarla.
- La mediana de los efectos queda 29 dB por debajo de la mezcla y el máximo, 4,6 dB por debajo. El máximo corresponde a un «whoosh» de corte; ningún efecto tapa la voz.

## Intacto

- La música «Little Tricks» y la voz real de Eutiquio, con la mezcla de la V-192.
- Las dos frases observadas en la voz, «Muy pronto podrás atender aquí» y «completa y profesional».
- Los cortes y la duración.
- Los punch zooms de los cortes, Eutiquio cerca de cámara al abrir y al cerrar y el inserto del consultorio.
- Los 7 textos, sin cambiar una palabra.
- El cierre con el asterisco, «Muy pronto en Caracas.» y «Lista de espera: enlace en la bio.».

## Ficha técnica

- Archivo: RescueRiders_Pieza1_v7_borrador_duwu.mp4, md5 a274f61d8a1cd555ba602aa5aba10559.
- Video: 1080×1920, H.264, 30 fps, 945 cuadros, 31,5 s.
- Audio: AAC, 48 kHz, estéreo, 192 kbps.
- Sonoridad integrada: −14,5 LUFS (igual que la V-192).
- Pico verdadero: −2,6 dBFS.
- LRA: 3,2 LU.
- Scripts:
  - extraer.py: cuadros limpios;
  - duwu_p1_v7.py: composición;
  - sfx_p1.py: efectos.
- Datos: los cuadros de entrada de cada palabra están en eventos.json, y los tiempos de voz reconocidos en palabras_whisper.json.

## Para que César decida

- En «Sala de espera.» (de 3,5 a 7 s) Eutiquio no habla, solo suena la música. Esas tres palabras entran al ritmo del corte, cada 0,2 s, porque no hay voz con la cual sincronizarlas.
- En «Un consultorio real en Caracas.» la voz empieza con «Esto es…» y los textos entran cuando dice «un consultorio», a los 0,7 s.
- El último texto se apaga justo antes del fundido al cierre, para no duplicarse con «Lista de espera: enlace en la bio.» del asterisco.
- Las autorizaciones pendientes de la Pieza 1 (D-107 y D-109) siguen igual.
