[Justificación,](#justificación)
[Objetivo General,](#objetivo-general)
[Objetivos específicos,](#objetivos-específicos)

## **Descripción del proyecto:**

Este proyecto tiene como finalidad el diseño e implementación de un sistema que genere una nube de puntos de un espacio u objeto cuya ubicación es especificada por teclado o mediante gestos, esto empleando fusión sensorial. Para ello, se dispone de un sensor de ultrasonido y un sensor de infrarrojo que se situarán en una base rotatoria con dos grados de libertad de movimiento, lo cual permitirá un amplio campo de visión a los sensores. El ultrasonido y el infrarrojo serán colocados en el mismo plano, con una separación conocida entre ellos,  y de esta forma construir un resultado más preciso a partir de los datos obtenidos tomando en cuenta las virtudes de cada sensor. Para la percepción del ángulo al que apuntan los sensores, se realiza la calibración de la base  rotatoria y sus servos motores. Finalmente, utilizando la transformación de coordenadas esféricas a cartesianas se puede visualizar en una aplicación de alto nivel la nube de puntos resultante.

### Justificación:

Una nube de puntos es la representación geométrica con exactitud de la realidad física de un espacio u objeto compuesta por millones de puntos posicionados tridimensionalmente. Este producto brinda grandes facilidades en el análisis, estudio, investigación y planificación en áreas como la arquitectura, arqueología, estudio de escenarios, impresión de piezas 3D y su diseño, aplicaciones en realidad virtual, ingeniería y documentación de escenarios tales como culturales o escenas de crimen. Para llevar a cabo esta tarea se hará uso de fusión sensorial, ya que las medidas obtenidas por sensores individuales están limitadas a la precisión de dichos sensores, por lo cual, al emplear un mayor número de sensores del mismo tipo se obtendrán resultados de mayor precisión al unir estos datos. Es por esto, que se hará uso de un sensor infrarrojo para realizar medidas comprendidas de 10 cm a 48 cm, que serán complementadas con los datos obtenidos a través de un sensor ultrasonido cuyo rango eficaz es hasta los 3m. Para llevar a cabo un escaneo completo de un espacio cerrado, se realizará el montaje de estos sensores sobre una base giratoria con dos grados de libertad de movimiento, guiñeo y cabeceo. Se hará uso de pulsadores como sensores digitales que indiquen el inicio de la adquisición de datos a través de un sensor u otro. El resultado obtenido podrá ser observado en una interfaz gráfica asociada a este sistema.
	Cabe destacar, que los sensores de ultrasonido e infrarrojo a utilizar son de bajo costo, por lo cual tienen sus limitaciones individuales, sin embargo, al hacer uso de fusión sensorial se podrán complementar las virtudes de dichos sensores y generar resultados de mayor calidad.

### **Objetivo General:**

Diseñar e implementar un sistema de generación de nubes de puntos de un entorno cerrado haciendo uso de un sensor infrarrojo y de ultrasonido.

[Home](#descripción-del-proyecto)

### Objetivos específicos:

  1.Adquirir, acondicionar y procesar las señales analógicas enviadas por el sensor de infrarrojo para la determinación 
    de  las  distancias de los objetos relativas al sensor infrarrojo.

  2.Adquirir, acondicionar y procesar los datos enviados por el sensor de ultrasonido para la determinación de  las  
    distancias de los objetos relativas al sensor de ultrasonido.

  3.Obtener la coordenada x, y y z de los puntos de la superficie de los objetos adyacentes relativos al sensor a través 
    de la medición del ángulo de inclinación y el ángulo de giro de los sensores respecto a su base, y de la distancia del 
    objeto al sensor 

  4.Construir una base giratoria con dos grados de libertad de movimiento para el montaje del sistema de sensores, la 
    cual  pueda ser controlada manualmente mediante detección de gestos de la mano

  5.Emplear  un protocolo de comunicaciones  para la transmisión de datos desde el microcontrolador a la PC

  6.Apreciar el efecto de la etapa de preprocesamiento del sistema

  7.Emplear fusión sensorial para extender la cobertura espacial y temporal del sistema y aumentar su robustez  frente a 
    interferencias  y a errores inherentes a los sensores.

  8.Emplear fusión sensorial para reducir la incertidumbre y aumentar la resolución de los datos adquiridos del entorno.

  9.Generar una nube de puntos del ambiente de los sensores a través de los datos obtenidos por los diversos sensores
    del sistema

  10.Visualizar en tiempo real las nubes de puntos generadas utilizando una aplicación de alto nivel

### **Protocolo de comunicación DemoQE-PC:**

El protocolo de comunicación a implementar consta, en primera instancia, de un Byte de sincronización con la forma 0xFN, donde “F” es el número “1111” en base Hexadecimal que indica el inicio de una transmisión de datos, y “N” es la cantidad de canales analógico-digitales que serán enviados. Luego de esto, cada canal utilizado para el envío de información consta de 2 Bytes, en los cuales se encuentra contenida la información de 2 datos digitales y 1 dato analógico de 12 bits, con la estructura “0D1D2A1A1A1A1A1  0A1A1A1A1A1A1A1”, donde el bit más significativo de cada Byte que conforma el canal analógico-digital corresponde a un “0”, los siguientes dos bits del primer Byte (“D1D2”) corresponden a 2 datos digitales, y el resto de ellos (“A1A1A1A1A1”) conforman los 5 bits más significativos del dato analógico que se desea enviar. Así mismo, el segundo Byte del canal analógico-digital en cuestión, está conformado por los 7 bits menos significativos (“A1A1A1A1A1A1A1”) del dato analógico correspondiente a los 5 restantes que fueron enviados en el Byte anterior. A continuación se muestra la estructura del protocolo con dos canales analógico-digital:

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Protocolo%20de%20Comunicacion/Tabla_Protocolo_Com.jpg)

Para llevar a cabo la comunicación entre el DemoQE y la PC, se hizo uso de 5 canales analógico-digitales. El propósito de cada uno de los canales es el siguiente:

1 Canal para la transmisión de datos del sensor infrarrojo
2 Canales para la transmisión de datos del sensor ultrasonido
2 Canales para la transmisión de coordenadas a los servos motores de la base rotatoria

**Protocolo de comunicación particular para el sensor ultrasonido**

Para el caso particular del sensor ultrasonido, se tiene que los datos medidos por el microcontrolador tienen una resolución de 16 bits, por lo cual es necesario realizar una adaptación al protocolo. La modificación a realizar consiste en utilizar 2 canales analógico-digitales convencionales y utilizarlo como uno solo, con la salvedad de que no serán utilizados los bits correspondientes a los datos digitales. Para llevarse a cabo la transmisión de los datos, se divide en 2 Bytes el dato de 16 bits, tomando el bit más significativo de cada Byte para ser enviado como el bit menos significativo del primer Byte de cada canal.

### Acondicionamiento de señales analógicas

**Acondicionamiento sensor infrarrojo**

Con la finalidad de realizar la pertinente calibración del sensor infrarrojo, se realizan una serie de pruebas a diferentes distancias con alrededor de 3 mil muestras para cada caso, y así, obtener la curva característica del sensor.
Durante la adquisición de señales entregadas por el sensor infrarrojo, se pudo observar la aparición de una señal de ancho 10 ms (0,01 segundos) y período 50 ms (0,05 segundos) aproximadamente. Ahondando en el origen de dicha señal, se encontró que el sensor infrarrojo realiza un refrescamiento con una frecuencia aproximada de 20Hz, concordante con el periodo de la señal en cuestión. A continuación, se puede observar la gráfica de la señal mencionada cuando se realiza una medición a 28 cm nominales:

**Ruido por Refrescamiento**

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Ruido_Refrescamiento1.jpg)

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Ruido_Refrescamiento2.jpg)

Además de la perturbación antes mencionada, existe también una señal de ruido introducida por los servos motores de la base. Dicha señal tiene un período de 20 ms (0,02 segundos) y un ancho aproximado de 5 ms (0,005 segundos), lo que nos conduce hacia un ruido de 50 Hz. A continuación, se muestra la gráfica de la señal que incluye los dos ruidos mencionados cuando se realiza una medición a 28 cm nominales:

**Ruido por servo motores**

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Ruido_Servos1.jpg)

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Ruido_Servos2.jpg)

**Ruido por servo motores y refrescamiento**

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Ruido_RefrescamientoyServos.jpg)


Para dar solución a este problema de ruido, es necesaria la implementación de un filtro pasa bajas con una frecuencia de corte lo suficientemente menor a la frecuencia más baja de los ruidos implicados (20Hz). Para llevar a cabo esta tarea, se observa el espectro de la señal a analizar y así ver tanto la componente fundamental del ruido como sus armónicos. A continuación, se muestra la Transformada de Fourier de la señal en cuestión:

**Espectro de la señal de medición**

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Espectro_se%C3%B1al_ruido.jpg)

Como se puede observar, en el origen se encuentra un impulso con amplitud infinita correspondiente a la señal DC que se pretende observar para conocer la distancia medida por el sensor infrarrojo. Además de esto, se observa una señal centrada en aproximadamente 20Hz, que corresponde al ruido causado por el refrescamiento del sensor, y también se observa una componente de 50Hz relacionada al ruido introducido por los servos motores.
	
Para dar solución a estos problemas de ruido, es necesaria la implementación de un filtro pasa bajos cuya frecuencia de corte sea inferior a 10Hz, de esta forma, permitimos el paso de la componente frecuencial en el origen, y evitamos captar parte del espectro correspondiente al ruido. Para realizar el diseño del filtro, se utiliza la configuración Sallen-Key con un amplificador LM324, teniendo en cuenta las siguientes consideraciones:
estos valores de componentes corresponden al siguiente esquemático:

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Filtro/Circuito.jpg)

donde la frecuencia de corte viene dada por la ecuación

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Filtro/frec_corte.jpg)

si se desea que el filtro sea de tipo Butterworth, es necesario que

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Filtro/Q.jpg)
 
por lo tanto, tomando en cuenta que la ecuación para Q es

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Filtro/Q2.jpg)

se diseña el filtro con los siguientes valores de componentes

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Filtro/Valores_Componentes.jpg)

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Filtro/Q3.jpg)

el cual se aproxima al valor 0.707 correspondiente a un filtro Butterworth de segundo orden.

A continuación, se muestra la señal un vez filtrada

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Filtro/Filtro.jpg)

Al verificar el funcionamiento del filtro, se pudo notar en las especificaciones del LM324, que la salida máxima posible sin saturar es de 3.7V cuando la alimentación es de 5V, y dicho valor puede representar un riesgo para la tarjeta DEMOQE128, por lo cual fue necesaria la implementación de un circuito de seguridad que consta de un diodo Zener con valor máximo de 3V y una resistencia de protección de 100Ω. La configuración utilizada es mostrada a continuación:

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Filtro/proteccion.jpg)