[← Proyectos](../../README.md#proyectos)

# Abandono de clientes

Ordené las 2 113 cuentas de prueba según el riesgo de baja que estimó XGBoost

De las 212 cuentas con mayor puntuación, 162 correspondían a clientes que habían cancelado el servicio, un 76,4 % frente al 26,55 % del total

[Contratos, facturación y bajas](cuadernos/01_Analisis_del_abandono_de_clientes.ipynb)

Usé datos del contrato, la facturación y el hogar, excluí los identificadores, la ubicación, el motivo de baja y la puntuación de abandono del archivo original

Las cuentas de prueba ya se habían usado para validar una versión anterior del análisis

Los datos corresponden a un solo momento, para medir cuántas bajas evitaría una llamada haría falta seguir a los clientes en el tiempo y contar con un grupo de comparación

## Datos

La práctica utiliza `datos/Telco_customer_churn.xlsx`, con 7 043 cuentas en la hoja `Telco_Churn`

[Datos de clientes de IBM en Kaggle](https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset) · Los campos pueden variar según la versión del archivo
