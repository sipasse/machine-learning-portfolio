[← Proyectos](../../README.md#proyectos)

# Señales gamma del telescopio MAGIC

Con las diez mediciones originales, la máquina de vectores de soporte (SVM) alcanzó un 83,82 % de exactitud equilibrada en validación

Al reducirlas a cuatro componentes principales, la exactitud bajó al 78,57 % aunque los componentes conservaban el 88,14 % de la varianza de entrenamiento

[Comparación de clasificadores con y sin PCA](cuadernos/01_Clasificacion_de_senales_gamma.ipynb)

Comparé cuatro clasificadores con siete variables, con las diez mediciones y con los cuatro componentes

Mantuve juntos los perfiles idénticos y equilibré las clases después de ajustar la escala y el análisis de componentes principales (PCA)

## Datos e interpretación

Descarga `magic04.data` y las notas de [MAGIC en UCI](https://archive.ics.uci.edu/dataset/159/magic+gamma+telescope) y colócalos en `datos/`

La simulación tiene una proporción de señales mayor que la habitual en un telescopio, por eso conviene revisar también los falsos positivos al interpretar el 83,14 % de exactitud equilibrada

Práctica de clasificación adaptada de material de curso · R K Bock y P Savicky · [Licencia CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
