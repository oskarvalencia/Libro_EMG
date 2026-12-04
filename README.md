Este repositorio reúne tres registros del músculo tibial anterior, exportados con Delsys Trigno Discover (versión 2.1.1.0). El registro de contracción voluntaria máxima (CVM) proporciona una referencia para expresar la amplitud electromiográfica de las tareas funcionales como porcentaje de la CVM. Los registros de marcha y sentadilla unipodal incluyen, además, aceleración y velocidad angular en tres ejes para explorar en qué momentos del movimiento aumenta o disminuye la actividad muscular.
Archivos incluidos
Archivo	Duración	Muestras EMG	Contenido y uso
CVM.csv	9,990 s	21.460	Un canal de EMG del tibial anterior, identificado como TA. Permite calcular una amplitud de referencia, por ejemplo, el mayor valor RMS obtenido en una ventana durante la contracción.
MARCHA.csv	11,988 s	25.752	EMG del tibial anterior y señales inerciales del sensor identificado como TALON. Permite relacionar la activación muscular con el movimiento del talón y explorar posibles eventos del ciclo de marcha.
SENTADILLA UNIPODAL.csv	11,988 s	25.752	EMG del tibial anterior y señales inerciales del sensor identificado como CDM. Permite explorar cómo cambia la activación muscular a lo largo del ejercicio. La ubicación anatómica exacta de CDM no está especificada en el archivo.

| Archivo | Duración | Muestras EMG | Contenido y uso |
|---|---:|---:|---|
| `CVM.csv` | 9,990 s | 21.460 | Un canal de EMG del tibial anterior, identificado como `TA`. Permite calcular una amplitud de referencia, por ejemplo, el mayor valor RMS obtenido en una ventana durante la contracción. |
| `MARCHA.csv` | 11,988 s | 25.752 | EMG del tibial anterior y señales inerciales del sensor identificado como `TALON`. Permite relacionar la activación muscular con el movimiento del talón y explorar posibles eventos del ciclo de marcha. |
| `SENTADILLA UNIPODAL.csv` | 11,988 s | 25.752 | EMG del tibial anterior y señales inerciales del sensor identificado como `CDM`. Permite explorar cómo cambia la activación muscular a lo largo del ejercicio. La ubicación anatómica exacta de `CDM` no está especificada en el archivo. |


Formato y lectura de las señales
Los archivos CSV utilizan coma como separador de columnas y punto como separador decimal. Las primeras ocho filas contienen información de adquisición. La fila 6 identifica las variables y sus unidades, la fila 7 indica la frecuencia de muestreo y la fila 8 informa el intervalo entre muestras. Los datos numéricos comienzan en la fila 9.
Señal	Columnas de amplitud	Unidad	Frecuencia de muestreo
Electromiografía	EMG 1 (mV)	Milivoltios (mV)	2.148,1481 Hz
Aceleración	ACC X, ACC Y, ACC Z	Unidades de gravedad (g)	370,3704 Hz
Velocidad angular	GYRO X, GYRO Y, GYRO Z	Grados por segundo (°/s)	370,3704 Hz


Para analizar los datos, cada canal debe leerse junto con su propia columna de tiempo, expresada en segundos. En marcha y sentadilla, cada eje inercial contiene 4.440 muestras, mientras que la EMG contiene 25.752. Por eso, una misma fila puede corresponder a instantes distintos según el canal. Para superponer las señales, utiliza sus tiempos respectivos y conserva las filas con EMG válida aunque las columnas inerciales estén vacías.

Los archivos contienen amplitudes EMG en mV. La normalización a %CVM y la identificación de eventos, como el contacto del talón o el cambio de descenso a ascenso en la sentadilla, forman parte del análisis que puede realizar el lector.
