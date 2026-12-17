# Proyectos de análisis de datos

| Proyecto | Método | Resultado |
| --- | --- | --- |
| [Marketing bancario](proyectos/P01_marketing_bancario/README.md) | XGBoost | La precisión media al ordenar los contactos fue de 0,5871 frente a una referencia de 0,4595 |
| [Clasificación de partículas](proyectos/P02_clasificacion_de_particulas/README.md) | SVM y PCA | Al pasar de diez variables a cuatro componentes, la exactitud equilibrada bajó del 83,82 % al 78,57 % en validación |
| [Ventas en tiendas Rossmann](proyectos/P03_pronostico_de_ventas/README.md) | Promedio por tienda y XGBoost | El promedio por tienda tuvo el menor error porcentual en validación, con un RMSPE de 15,95 % frente al 16,41 % de los árboles |
| [Gastos médicos](proyectos/P04_gastos_medicos/README.md) | Regresión lineal | Al separar a fumadores y no fumadores, el error absoluto medio bajó de 4 273 a 3 023 |
| [Tarifas de taxi en Nueva York](proyectos/P05_tarifas_de_taxi_en_nueva_york/README.md) | XGBoost | El error absoluto medio fue de 1,92 dólares en 7 310 viajes |
| [Lluvia en Australia](proyectos/P06_lluvia_en_australia/README.md) | Bosque aleatorio y regresión logística | El bosque detectó el 74,12 % de los días de lluvia, frente al 51,31 % de la regresión logística |
| [Abandono de clientes](proyectos/P07_abandono_de_clientes/README.md) | XGBoost | De las 212 cuentas con mayor riesgo estimado, 162 correspondían a clientes que habían cancelado el servicio |
| [Eventos poco frecuentes](proyectos/P08_eventos_poco_frecuentes/README.md) | LightGBM | Al bajar el umbral, el modelo detectó 8 casos más y generó 14 falsas alarmas adicionales |
| [Trayectoria universitaria](proyectos/P09_trayectoria_universitaria/README.md) | CatBoost | El modelo identificó a 78 de los 127 estudiantes que seguían matriculados |

## Datos y ejecución

Los cuadernos incluyen los gráficos y las tablas de cada análisis

Usé Python 3.10 y Jupyter, las versiones de las bibliotecas están en [requirements.txt](requirements.txt)

```bash
python -m pip install -r requirements.txt
```

Cada proyecto indica la fuente de los datos, algunos requieren los archivos originales del curso

En cada proyecto, crea la carpeta `datos/` al lado de `cuadernos/` y guarda allí los archivos

Abre Jupyter en `cuadernos/` y ejecuta los archivos en orden numérico

Las tablas intermedias y las predicciones se guardan en `resultados/`
