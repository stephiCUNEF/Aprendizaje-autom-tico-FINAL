# Aprendizaje-autom-tico-FINAL

# Predicción de cancelaciones de reservas de hotel

Trabajo grupal de la asignatura de Aprendizaje Automático del Máster en Ciencia de Datos de CUNEF Universidad (curso 2026-2027).

## Autores

- Isaac Parro (isaac.parro@cunef.edu)
- María del Carmen Muñoz (mariadelcarmen.munoz@cunef.edu)
- Stephanie Castroni (stephanie.castroni@cunef.edu)
- Álvaro Rodríguez (a.rodriguezprada@cunef.edu)


## Descripción del proyecto

El objetivo del trabajo es predecir la probabilidad de cancelación de una reserva utilizando únicamente la información disponible en el momento en el que se confirma. Esto permitiría al hotel identificar las reservas con mayor riesgo y tomar medidas antes de la llegada del cliente.

Utilizamos el dataset Hotel Booking Demand, disponible en [Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand), que contiene 119.390 reservas de dos hoteles de Portugal entre 2015 y 2017. Tras la limpieza, nos quedamos con 87.208 reservas, de las cuales un 27,5 % fueron canceladas.

Eliminamos las variables que presentan riesgo de fuga de información y dividimos los datos por fecha de llegada, utilizando las reservas hasta febrero de 2017 para train y las de marzo a agosto de 2017 para test.


## Modelos y resultados

- DummyClassifier (modelo de referencia).
- Regresión logística (sin pesos, con pesos de clase y con SMOTE).
- Naive Bayes gaussiano.
- models: modelos entrenados.
- Árbol de decisión.
- Random Forest.
- XGBoost.

Comparamos los modelos mediante validación cruzada estratificada de 5 particiones y GridSearchCV, utilizando el ROC-AUC como métrica principal. También realizamos una validación temporal dentro de train.

Finalmente, nos quedamos con Random Forest con un umbral de 0,31, obteniendo un AUC de 0,779 y un F1 de 0,593 en test. El modelo detecta el 58 % de las cancelaciones y acierta en el 61 % de las reservas que predice como canceladas.

También analizamos cómo afecta al rendimiento de los modelos incluir `country` y mantener los duplicados.


## Estructura del repositorio


- `data/raw`: dataset original.
- `data/processed`: datos procesados.
- `html`: notebooks en formato HTML.
- `images`: gráficos generados.
- `notebooks`: código del trabajo.
- `requirements.txt`: librerías necesarias.


## Notebooks

1. `01_EDA.ipynb`: análisis exploratorio y limpieza de los datos.
2. `02_preparacion_datos.ipynb`: selección de variables, división temporal y codificación.
3. `03_modelos.ipynb`: entrenamiento, comparación, evaluación e interpretación de los modelos.
4. `04_experimento_con_duplicados.ipynb`: análisis del efecto de los duplicados.


## Ejecución del proyecto

Instalar las librerías desde la carpeta principal del repositorio:

```bash
pip install -r requirements.txt
```

El dataset original se encuentra en `data/raw/hotel_bookings.csv`.

Abrir Jupyter desde la carpeta `notebooks` y ejecutar los cuatro cuadernos en orden. Los propios notebooks generan los datos procesados, los gráficos y los modelos.

Utilizamos `random_state=42` para facilitar la reproducibilidad de los resultados.



## Referencia del dataset
Antonio, N., Almeida, A. y Nunes, L. (2019). Hotel booking demand datasets. Data in Brief, 22, 41-49.
