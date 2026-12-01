# RescueRiders Pieza 2 corta · Ficha del borrador v2

Estado: **BORRADOR PARA CÉSAR.** No es candidata, no va a Polimnia, no se publica ni se programa nada. Pieza: «Lo que revisamos antes de sumar un consultorio», montaje corto con los puntos 1 y 6 de la escaleta V-193, sobre la base de la V-194 (D-117).

## Ficha técnica

| Dato | V-194 (corta v1) | v2 (este borrador) |
|---|---|---|
| Resolución | 1080×1920 | 1080×1920 |
| Cuadros por segundo | 30 | 30 |
| Cuadros | 381 | 381 |
| Duración | 12,7 s | 12,7 s |
| Audio | voz de Eutiquio, AAC 48 kHz, sin música | el mismo, copiado sin recodificar |
| MD5 del flujo de audio | 83ec9e6a5c4e4ad783ea16a6e215fa6f | 83ec9e6a5c4e4ad783ea16a6e215fa6f (idéntico) |
| MD5 del archivo | 319f7dae76d4ccd2f1833a45b227ab10 | 8bde89bccd89911ea0a2f6898c521502 |

Sonoridad (medida de Clío y Polimnia sobre la V-194, sin cambios): −14,3 LUFS integrados, pico real −2,5 dBTP.

Por qué 12,7 s y no unos 15 s: los dos clips limpios (1 y 3) suman unos 15,8 s en bruto, pero la voz útil ocupa unos 8,5 s. Se mantuvo el montaje de la V-194 tal cual, como pide la orden. Llegar a 15 s solo alargaría la tarjeta en silencio o los planos sin voz.

## Montaje (igual a la V-194)

El borrador se reconstruyó desde los brutos de la carpeta «RescueRiders 2», porque la V-194 tiene los textos quemados. Los cortes, los tiempos y los encuadres se midieron sobre la V-194: los tiempos por correlación de audio y los encuadres por coincidencia de imagen.

| Cuadros | Toma | Bruto y tiempo | Encuadre |
|---|---|---|---|
| 0–60 | Sala de espera, plano abierto con acercamiento lento | clip 1 (20261128_192237), desde 3,53 s | ancho visible de 1.880 a 1.857 px del bruto |
| 61–121 | Sala de espera, plano cerrado | clip 1, desde 5,56 s | 1.188 px |
| 122–178 | Junto al sillón, plano completo | clip 3 (20261128_193704), desde 0,56 s | completo |
| 179–222 | Inserto de la lámpara | clip 2 (20261128_193430), desde 0,5 s | 648 px, arriba |
| 223–267 | Junto al sillón, plano cerrado | clip 3, desde 3,93 s | 1.296 px |
| 268–277 | Fundido a la tarjeta #344C4C | | |
| 273–380 | Tarjeta con el isotipo de la V-194 | | |

## Subtítulos (tratamiento vigente de la casa, el de la v12 de la Pieza 1)

Las frases tienen de 2 a 4 palabras. La línea principal va en Poppins ExtraBold crema #F0EED6 (100 px) con borde #344C4C. La frase clave va en una segunda línea en Poppins ExtraBold amarillo #E3C16F (84 px), y entra cuando se dice. Los bloques entran con un fundido de 5 cuadros y salen con uno de 4, sin pop visual y sin cursivas. En el video, el bloque va abajo y termina en y = 1.490. En la tarjeta, va bajo el isotipo. El texto está en pantalla desde el cuadro 0. Las marcas de tiempo de la voz salen de una transcripción automática (faster-whisper) y se revisaron contra lo que dice Eutiquio.

| Cuadros | Línea principal | Segunda línea |
|---|---|---|
| 0–74 | Ningún consultorio | entra a Clinnio |
| 77–119 | sin que lo | verifiquemos. |
| 124–177 | El equipo es | de cada consultorio; |
| 181–203 | lo nuestro es | verificar |
| 204–230 | que el espacio | sea real |
| 232–266 | y esté | listo. |
| 283–331 | Muy pronto, | lista de espera |
| 334–380 | enlace en la bio. | sin segunda línea |

Se quitaron los titulares de la V-194 «ASÍ VERIFICAMOS», «ESPACIO REAL Y LISTO» y «SOLO VERIFICADOS». Los dos primeros afirman algo que todavía no tiene respaldo y el tercero quedó escalado en V-200. Ahora el texto en pantalla solo transcribe lo que dice Eutiquio, más el cierre.

## Grado de color

Se usó el mismo grado «clínico» de la v12 de la Pieza 1. El blanco de pared se lleva a un neutro apenas verde azulado (RGB 228, 233, 234), con una ganancia constante por clip para que los acercamientos no cambien la exposición. El balance y la exposición se ajustan por separado. Además, lleva un hombro suave sobre 205, negros levantados 6 puntos y saturación ×0,94.

Medición de tono en 11 cuadros (10 a 260, cada 25):

| Indicador | V-194 | v2 | Pieza 1 v12 (referencia de la casa) |
|---|---|---|---|
| Luma media (0-255) | 112,5 | 144,7 | 143,3 |
| Percentiles 5 / 95 | 31 / 195 | 46 / 236 | 31 / 234 |
| Pared blanca, RGB | 186, 189, 187 (gris) | 212, 216, 215 | 212, 216, 215 |
| Rojo menos azul, cuadro completo | +1,4 | +1,0 | −0,4 |
| Piel, RGB | 132, 99, 88 | 165, 130, 115 | 168, 134, 114 |

La v2 queda con el mismo blanco de pared y la misma piel que la v12 de la Pieza 1, así que las dos piezas se ven como una serie.

## Portada

- **Archivo:** portada_P2_titular.png, 1080×1920 (md5 6d8700d0f52b9bec8e12b59387f389c9), con su prueba de lectura a 160 px y en recorte 3:4 (portada_P2_prueba_160px_3x4.png).
- **Estilo:** titular gigante, como la portada D de la Pieza 1. Dice «LO QUE / REVISAMOS» en Poppins ExtraBold crema con borde #344C4C, y encima «Para profesionales de la salud» en Poppins SemiBold amarillo.
- **Base:** un cuadro real del clip 3 a los 4,0 s, con el mismo grado clínico del video.
- **Ajustes aprendidos de V-202:**
  - No lleva el dominio, porque clinnio.com.ve no resuelve.
  - Nombra al público.
  - El grado es el mismo del video.
- **Lectura:** el titular se lee a 160 px y queda entero dentro del recorte 3:4.
- **Lo que no lleva:** paneles ni isotipo.

## Bloqueos conocidos que no dependen de Talía

1. **La afirmación de verificación sigue sin respaldo (V-200, punto 1, y V-199).** Eutiquio dice «Ningún consultorio entra a Clinnio sin que lo verifiquemos» y «lo nuestro es verificar que el espacio sea real y esté listo», pero hoy no hay ningún consultorio verificado. La fila 23 de Afirmaciones es solo interna hasta T140 y la confirmación escrita de Francis (A-022). «Real y listo» sigue escalado a César (V-200, punto 2). Estas frases están en la voz, así que no se pueden quitar solo con el texto en pantalla. El título de la portada («Lo que revisamos») depende de lo mismo.
2. **La pantalla del teléfono, visible desde los 2,4 s (cuadros 72 a 121, aproximadamente).** Falta que Francis confirme por escrito que es una pantalla real de la plataforma y no una maqueta. Si no lo confirma, se recorta o se tapa en una versión siguiente. En este borrador sigue igual que en la V-194.
3. **La música.** No hay registro de que César la haya elegido, así que el borrador sigue solo con la voz y la tarjeta final (de 9,3 a 12,7 s) queda en silencio. Cuando César elija la pista, se mezcla y se vuelven a medir la sonoridad, la licencia y la inteligibilidad.

## Desviaciones y notas

1. El texto de cierre «Muy pronto, / lista de espera» y «enlace en la bio.» solo vale hasta el 06/12/2026. Con un Go el 03/12, la tarjeta cambia.
2. «entra a Clinnio»: la transcripción automática oyó «entre el clínico», pero el inventario revisado (D-110) dice «entra a Clinnio», y eso es lo que se escribió. Conviene que César lo escuche.
3. La frase clave «verifiquemos.» queda en amarillo porque es la palabra clave de la oración, pero cae justo en la afirmación bloqueada. Si César prefiere no resaltarla, se cambia a una sola línea.
4. Los encuadres se midieron contra la V-194 con una tolerancia de unos 20 px del bruto 4K, sin diferencia visible.
5. Entre bloques hay pausas de 2 a 4 cuadros sin texto (cuadros 75–76, 120–123, 178–180 y 267–282), que coinciden con los cortes y el fundido.
6. El isotipo de la tarjeta es el mismo de la V-194, tomado de su cuadro 290, sin recrearlo.

## Costo

Costo de esta iteración: sin dato (falta la lectura del saldo antes y después en Configuración → Uso y créditos).
