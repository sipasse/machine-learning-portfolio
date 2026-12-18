[← Proyectos](../../README.md#proyectos)

# Ventas diarias en tiendas Rossmann

Para pronosticar las ventas de un lunes con promoción, tomé como referencia los lunes anteriores con promoción de esa misma tienda

Comparé esa regla con dos modelos de XGBoost en periodos de 48 días

[01 · Ventas y calendario de tiendas](cuadernos/01_Ventas_y_calendario_de_tiendas.ipynb)

[02 · Pronóstico de ventas](cuadernos/02_Pronostico_de_ventas.ipynb)

## Error en validación

| Modelo | RMSE en unidades de venta | RMSPE |
| --- | ---: | ---: |
| Promedio histórico por tienda | 1 105,05 | 15,95 % |
| Árboles de XGBoost | 999,02 | 16,41 % |
| Modelo lineal de XGBoost | 2 538,09 | 43,34 % |

Los árboles tuvieron el menor error en unidades de venta, el promedio por tienda tuvo el menor error porcentual

Elegí el promedio porque un error de 100 unidades pesa más en un día de pocas ventas, el RMSPE recoge esa diferencia y excluye los días sin ventas

En los últimos 48 días con ventas conocidas, el promedio por tienda obtuvo un RMSPE del 14,29 %

## Datos

Coloca `train.csv`, `test.csv`, `store.csv` y `sample_submission.csv` del [concurso Rossmann de Kaggle](https://www.kaggle.com/competitions/rossmann-store-sales/data) en `datos/`

Los modelos de XGBoost usan una única ficha por tienda, por lo que se desconoce cuándo estuvieron disponibles algunos datos sobre las promociones y la competencia

El promedio histórico seleccionado prescinde de esos campos

Práctica adaptada de un ejercicio de curso sobre modelos de potenciación por gradiente
