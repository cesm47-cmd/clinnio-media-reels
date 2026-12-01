# RescueRiders Pieza 1 · Ficha del borrador estilo Duwu v12

Estado: **BORRADOR PARA CÉSAR.** No es candidata, no va a Polimnia, no se publica ni se programa nada.

## Ficha técnica

| Dato | v10 | v12 |
|---|---|---|
| Resolución | 1080×1920 | 1080×1920 |
| Cuadros por segundo | 30 | 30 |
| Cuadros | 845 | 845 |
| Duración | 28,17 s | 28,17 s (28,1667) |
| Audio | AAC 48 kHz, 1.322 paquetes | copiado sin recodificar de la v10 |
| MD5 del flujo de audio | 5114b11b189326cbbd1ce06b07013b4a | 5114b11b189326cbbd1ce06b07013b4a (idéntico) |
| Pico de audio | −2,5 dBFS | −2,5 dBFS |
| MD5 del archivo | 0bd8a764ea3e5b5a9fedc26b1e1328e3 | 72cb756fbca0bea5fd44d4c01eddbd3e |

Cortes, tiempos, encuadres, zooms, inserto y tarjeta final salen del guion de la v10 sin cambios (duwu_p1_v12.py importa duwu_p1_v10 y solo reemplaza el grado de color y los subtítulos).

## Subtítulos

Línea principal en Poppins ExtraBold crema #F0EED6 (100 px) con borde #344C4C; frase clave en segunda línea, Poppins ExtraBold amarillo #E3C16F (84 px). Sin cursivas ni manuscritas. Entrada con fundido de 5 cuadros y salida de 4, sin pop visual por palabra. Mismas posiciones de la v8 a la v10.

| Bloque | Posición | Línea principal | Segunda línea |
|---|---|---|---|
| 1 | abajo | Un consultorio real | en Caracas. |
| 2 | arriba | Sala de | espera. (sin voz, al ritmo de la música) |
| 3 | abajo | Recepción y | sala de espera. |
| 4 | abajo | Sala de | tratamiento. |
| 5 | arriba | Espacios clínicos | de distintas especialidades. |
| 6 | abajo | Muy pronto, | por horas |
| 7 | abajo | con Clinnio. | sin segunda línea |
| 8 | abajo | Únete a la lista | de espera: |
| 9 | abajo | enlace en la bio. | sin segunda línea |

## Grado de color

Grado «clínico» por toma: ganancias constantes calculadas sobre el blanco de pared (píxeles claros y poco saturados de 10 cuadros por toma) hacia un blanco neutro levemente verde azulado (RGB 228, 233, 234). Balance de blancos y exposición por separado, hombro suave sobre 205 para no quemar blancos, negros levantados 6 puntos (contraste suave) y saturación ×0,94. Sin el grado cálido de la v10.

## Tono logrado

Referencia: el archivo del reel de referencia (Dra. Ylia Machado, @od.yliamachado, sobre bótox, 14 s, plano fijo en su consultorio) **no estaba disponible en el proyecto**. El trabajo se hizo a partir de la descripción verificada que dio César: imagen luminosa, limpia y natural, sin grado pesado; blancos limpios y tonos blancos y verde azulados de clínica; piel natural sin tinte cálido; contraste suave. Por eso la comparación numérica es solo contra la v10; contra la referencia es cualitativa.

Medición en 16 cuadros (15 a 690, cada 45; tarjeta final excluida):

| Indicador | v10 | v12 | Lectura frente a la descripción de la referencia |
|---|---|---|---|
| Luma media (0-255) | 108,4 | 143,3 | más luminosa, como pide la referencia |
| Percentiles 5 / 95 | 19 / 189 | 31 / 234 | blancos limpios y negros levantados: contraste suave |
| Pared blanca, RGB | 210, 210, 193 (amarilla) | 212, 216, 215 (neutra, leve verde azulado) | blanco de clínica |
| Rojo menos azul, cuadro completo | +22,2 | −0,4 | se elimina la dominante cálida |
| Piel, RGB | 135, 108, 84 | 168, 134, 114 | piel más clara y natural |
| Piel, relación R/B | 1,61 | 1,47 | menos tinte cálido, sin volverse fría |

Hoja de comparación: RR1_comparacion_v10_v12.png.

## Desviaciones

1. La mezcla de la v10 incluye un pop suave por palabra a −30 dB y los whooshes de los cortes (sfx_p1_v9.py). Siguen sonando porque el audio no se toca; los subtítulos ya no tienen pop visual. Quitarlos exige una nueva mezcla.
2. La segunda línea entra cuando se dice su palabra, no junto con la principal, para mantener la sincronía.
3. «con Clinnio.» y «enlace en la bio.» no tienen segunda línea: son frases de cierre sin palabra clave aparte.
4. En «Recepción y / sala de espera.» la frase clave es la segunda mitad de la oración.
5. Los subtítulos conservan las posiciones de la v8 a la v10 (arriba o abajo), no el tercio inferior fijo de la referencia, como pide la orden.
6. Los cuadros de la tarjeta final no llevan el grado nuevo; el fundido hacia la tarjeta parte del cuadro clínico.
7. La medición de piel usa una máscara automática de tonos de piel; es orientativa.

## Costo

Costo de esta iteración: sin dato (falta la lectura del saldo antes y después en Configuración → Uso y créditos).
