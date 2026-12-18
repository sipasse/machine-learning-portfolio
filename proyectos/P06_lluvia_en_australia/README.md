[← Proyectos](../../README.md#proyectos)

# Días de lluvia en Australia

El bosque aleatorio detectó más días de lluvia, pero casi la mitad de sus alertas fueron falsas

| Modelo | Precisión | Sensibilidad | F1 |
| --- | ---: | ---: | ---: |
| Regresión logística | 71,12 % | 51,31 % | 0,5961 |
| Bosque aleatorio equilibrado | 51,21 % | 74,12 % | 0,6057 |

[01 · Preparación y regresión logística](cuadernos/01_Preparacion_y_regresion_logistica.ipynb) ajusta las transformaciones con los datos anteriores a 2015 y guarda las tres particiones

[02 · Árboles y bosques aleatorios](cuadernos/02_Arboles_y_bosques_aleatorios.ipynb) compara los modelos en las mismas estaciones y comprueba una predicción individual

## Horario de las mediciones

La temperatura máxima y las ráfagas más fuertes pueden registrarse después de las tres de la tarde

Usé los registros del día completo para clasificar `RainTomorrow`, un pronóstico a las tres de la tarde requeriría entrenar y evaluar de nuevo los modelos con los datos disponibles a esa hora

[Horarios de medición del servicio meteorológico australiano](https://www.bom.gov.au/climate/dwo/IDCJDW0000.shtml)

## Datos

Guarda el archivo de [lluvia en Australia publicado en Kaggle](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package) como `datos/weatherAUS.csv`

La versión usada en la práctica contiene 145 460 filas

Ejecuta el primer cuaderno antes del segundo para generar localmente las transformaciones y los archivos que necesita el bosque
