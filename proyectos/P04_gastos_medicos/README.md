[← Proyectos](../../README.md#proyectos)

# Gastos médicos

Comparé una regresión para todos los asegurados con dos regresiones separadas, una para fumadores y otra para no fumadores

Al separar los grupos, la relación del gasto con la edad y el índice de masa corporal puede variar entre ambos

[Regresiones y errores por grupo](cuadernos/01_Analisis_de_gastos_medicos.ipynb)

Usé los mismos 267 registros de prueba en ambos casos y mantuve los perfiles idénticos en la misma partición

| Error absoluto medio | Modelo conjunto | Modelos por grupo |
| --- | ---: | ---: |
| Todos los registros | 4 273 | 3 023 |
| No fumadores | 2 955 | 2 506 |
| Fumadores | 8 922 | 4 845 |

La reducción fue mayor entre fumadores, aunque esta comparación no permite establecer una relación causal

## Datos

El ejercicio de seguros de ACME utiliza los mismos 1 338 registros que [la tabla de seguros del libro de Brett Lantz](https://github.com/stedy/Machine-Learning-with-R-datasets/blob/master/insurance.csv)

Guarda el archivo separado por comas como `datos/medical_charges.txt` y conserva la cabecera original

El cuaderno muestra resultados agrupados y los diagramas con observaciones individuales se generan al ejecutar el código localmente
