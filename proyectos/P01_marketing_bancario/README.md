[← Proyectos](../../README.md#proyectos)

# Marketing bancario

Para decidir a quién llamar primero, ordené los contactos según la probabilidad de que contrataran un depósito a plazo

Dejé fuera la duración de la llamada porque solo se conoce al colgar

[01 · Historial de contactos](cuadernos/01_Historial_de_contactos.ipynb)

[02 · Clasificación e importancia de las variables](cuadernos/02_Clasificacion_e_importancia_de_variables.ipynb)

## Contrataciones por periodo

La proporción de clientes que contrataron el depósito pasó del 16,14 % en validación al 45,95 % en prueba

En ese último periodo, XGBoost obtuvo una precisión media de 0,5871 frente a 0,4595 al asignar la misma puntuación a todos los contactos

Con un umbral de 0,5, el modelo solo detectó al 16 % de quienes contrataron

El archivo conserva el orden de las llamadas, pero faltan las fechas completas y los identificadores de cliente, así que una misma persona podría aparecer en varios periodos

## Datos

Extrae `bank-additional-full.csv` del [conjunto de marketing bancario de UCI](https://archive.ics.uci.edu/dataset/222/bank+marketing) y guárdalo en `datos/`

Usé `OMP_NUM_THREADS=2` antes de iniciar Python, cambiar el número de hilos puede alterar el número de árboles seleccionado

[Moro, Cortez y Rita, 2014](https://doi.org/10.1016/j.dss.2014.03.001) · [Licencia CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
