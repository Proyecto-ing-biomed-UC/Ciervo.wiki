# Carga de Datos de

En esta sección se describen los datos de ejemplo que se encuentran disponibles en la librería. Los datos de ejemplo son señales EMG y de aceleración de una persona caminando. Todas señales se encuentran sampleadas a 250 Hz.

## Marcha
### `example_marcha` 
Contiene 17 archivos de caminata, para un total de **6.3 Minutos**. Para cargar los datos se debe ejecutar el siguiente comando:
```python
from ciervo.io import example_marcha
data = example_marcha()
```

data es un una lista que contiene dataframes con las siguientes columnas: 
* `Elapsed Time`: Tiempo en segundos
* `Isquio`: Señal EMG del musculo isquiotibial
* `Cuadriceps`: Señal EMG del musculo cuadriceps
* `GLMedio`: Señal EMG del musculo gluteo medio
* `AductorLargo`: Señal EMG del musculo aductor largo
* `Angle`: Angulo de la rodilla en grados

El sensor IMU y EMG se ubico en el costado de la pierna derecha, cerca del bolsillo del pantalón. `GLMedio` no se encuentra en los datos de `example_marcha_larga`.


### `example_marcha_larga`
Contiene 3 archivos de caminata, para un total de **40.4 minutos**. Para cargar los datos se debe ejecutar el siguiente comando:
```python
from ciervo.io import example_marcha_larga
data = example_marcha_larga()
```

data es un una lista que contiene dataframes con las siguientes columnas:
* `Elapsed Time`: Tiempo en segundos
* `Isquio`: Señal EMG del musculo isquiotibial
* `Cuadriceps`: Señal EMG del musculo cuadriceps
* `AductorLargo`: Señal EMG del musculo aductor largo
* `Angle`: Angulo de la rodilla en grados
* `Accel X`: Aceleración en el eje X
* `Accel Y`: Aceleración en el eje Y
* `Accel Z`: Aceleración en el eje Z
* `Gyro X`: Velocidad angular en el eje X
* `Gyro Y`: Velocidad angular en el eje Y
* `Gyro Z`: Velocidad angular en el eje Z

El sensor IMU y EMG se ubico en el costado de la pierna derecha, cerca del bolsillo del pantalón. `GLMedio` no se encuentra en los datos de `example_marcha_larga`.


# Añadir labels a los datos
hola

# Split de los datos / Train-Test Split
hola

# Visualización de los datos
hoas
