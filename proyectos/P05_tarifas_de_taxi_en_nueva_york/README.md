[← Proyectos](../../README.md#proyectos)

# Tarifas de taxi en Nueva York

Estimé el precio de cada viaje con la hora de salida, el número de pasajeros y las coordenadas de origen y destino

Leí el archivo de 5,70 GB por bloques y seleccioné 111 189 viajes con una semilla fija

[01 · Muestreo y exploración](cuadernos/01_Muestreo_y_exploracion.ipynb)

[02 · Distancias y zonas](cuadernos/02_Distancias_y_zonas.ipynb)

[03 · Estimación de tarifas](cuadernos/03_Estimacion_de_tarifas.ipynb)

Calculé la distancia en línea recta y usé BIRCH para agrupar puntos de salida y llegada cercanos

Comparé la tarifa media, la regresión Ridge, un bosque aleatorio y dos configuraciones de XGBoost

## Errores por distancia

Elegí XGBoost con árboles de profundidad 5 por su menor RMSE en 2014

En los 7 310 viajes de prueba de 2015, el RMSE fue de 3,43 dólares y el error absoluto medio fue de 1,92 dólares

El error absoluto medio pasó de 1,24 dólares en trayectos de menos de 2 km a 5,15 dólares en los de 10 a 20 km

La prueba excluyó los trayectos de menos de 500 metros y los viajes fuera de los límites de ubicación o pasajeros, el archivo de Kaggle con 9 914 viajes sí incluye casos de ese tipo

## Datos

Guarda `train.csv`, `test.csv` y `sample_submission.csv` del [concurso de taxis de Nueva York en Kaggle](https://www.kaggle.com/competitions/new-york-city-taxi-fare-prediction/data) en `datos/`

Práctica adaptada de un ejercicio de estimación de tarifas · [Lectura sobre XGBoost](https://towardsdatascience.com/mastering-xgboost-2eb6bce6bc76)
