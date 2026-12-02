# Sprint 12: selección de región para nuevos pozos

Análisis de datos y machine learning para recomendar una región donde desarrollar 200 pozos petroleros para OilyGiant, considerando la ganancia potencial y el riesgo de pérdidas.

## Objetivo

Entrenar un modelo de regresión lineal para cada una de tres regiones, seleccionar pozos según las reservas predichas y determinar qué región cumple el límite de riesgo del negocio.

## Datos

Cada archivo contiene 100,000 pozos y las columnas `id`, `f0`, `f1`, `f2` y `product`.

- `f0`, `f1` y `f2`: características de los pozos.
- `product`: reservas en miles de barriles.
- `id`: identificador; no se usa como característica del modelo.

Los datos son sintéticos y se encuentran en `datasets/`.

## Método

- División de entrenamiento y validación: 75:25.
- Modelo: regresión lineal.
- Métrica de evaluación: RMSE.
- Presupuesto: $100 millones para 200 pozos.
- Ingreso: $4,500 por unidad de `product`.
- Riesgo y ganancia: 1,000 muestras bootstrap; en cada muestra se consideran 500 pozos y se seleccionan los 200 con las predicciones más altas.
- Criterio de selección: riesgo de pérdidas menor al 2.5 %.

## Resultados del modelo

| Región | Reserva media predicha (miles de barriles) | RMSE |
|---|---:|---:|
| 0 | 92.59 | 37.58 |
| 1 | 68.73 | 0.89 |
| 2 | 94.97 | 40.03 |

## Resultados del bootstrapping

| Región | Ganancia media | IC del 95 % | Riesgo de pérdidas |
|---|---:|---:|---:|
| 0 | $3.96 millones | −$1.11 a $9.10 millones | 6.9 % |
| 1 | $4.56 millones | $0.34 a $8.52 millones | 1.5 % |
| 2 | $4.04 millones | −$1.63 a $9.50 millones | 7.6 % |

## Conclusión

Se recomienda la Región 1. Es la única con un riesgo estimado de pérdidas inferior al límite de 2.5 % y presenta la mayor ganancia media estimada.

## Estructura del proyecto

- `notebook.ipynb`: análisis, modelo y evaluación.
- `datasets/`: archivos CSV de las tres regiones.
- `requirements.txt`: dependencias de Python.
- `.gitignore`: archivos locales excluidos de Git.

## Reproducir el análisis

1. Instala las dependencias con `pip install -r requirements.txt`.
2. Abre el notebook en VS Code o Jupyter.
3. Ejecuta las celdas en orden.