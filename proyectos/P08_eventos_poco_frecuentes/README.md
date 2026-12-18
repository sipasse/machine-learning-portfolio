[← Proyectos](../../README.md#proyectos)

# Detección de eventos poco frecuentes

Solo 1 000 de los 60 000 registros correspondían a eventos positivos, un modelo que siempre predijera la clase negativa acertaría el 98,33 % de las veces y pasaría por alto todos los eventos

[Clasificación con LightGBM](cuadernos/01_Clasificacion_con_LightGBM.ipynb)

Comparé un modelo con pesos de clase y otro sin ellos, para elegir el umbral reservé 100 casos positivos y 5 900 negativos

| Umbral en la prueba interna | Eventos detectados | Falsas alarmas | F1 |
| --- | ---: | ---: | ---: |
| 0,5 | 147 | 19 | 0,8033 |
| 0,31455 | 155 | 33 | 0,7990 |

Con el umbral más bajo, el modelo detectó ocho eventos más y generó catorce falsas alarmas adicionales

El archivo no indica cuánto cuesta pasar por alto un evento ni atender una falsa alarma

## Datos

El archivo `datos/train.csv` contiene 170 variables anónimas, el identificador `Id` y la etiqueta binaria `Predicted`

Las 16 000 observaciones de `datos/test.csv` tienen los mismos predictores y carecen de etiqueta

El código guarda las puntuaciones y las decisiones por separado

Los registros de prueba se usaron para validar una versión anterior del análisis

Para repetir el análisis hacen falta los archivos originales del curso
