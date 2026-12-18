[← Proyectos](../../README.md#proyectos)

# Trayectoria universitaria después de dos semestres

CatBoost tuvo más dificultades para identificar a los estudiantes que seguían matriculados

De los 127 que continuaban la carrera, el modelo identificó a 78, clasificó a 19 como casos de abandono y a 30 como graduados

[Clasificación de los resultados académicos](cuadernos/01_Clasificacion_de_resultados_academicos.ipynb)

Comparé dos configuraciones de Gradient Boosting, un bosque aleatorio y CatBoost con los mismos cinco pliegues de validación

En los 708 casos de prueba, CatBoost obtuvo un F1 de 0,5149 para los estudiantes que seguían matriculados y un F1 macro de 0,7119

Esos 708 casos habían servido para validar una versión anterior del análisis, el resultado no permite saber cómo funcionaría el modelo con una promoción posterior

## Datos

El archivo `datos/train.csv` reúne 3 539 estudiantes, 36 variables predictoras, el identificador `Id` y la categoría `Target`

Los 885 registros de `datos/test.csv` carecen de etiqueta y las predicciones conservan los códigos originales de abandono (0), continuidad (1) y graduación (2)

Las variables incluyen notas del segundo semestre, por lo que el análisis solo tiene sentido una vez que se conocen esas calificaciones

Los dos archivos proceden del material del curso y se necesitan para repetir el análisis
