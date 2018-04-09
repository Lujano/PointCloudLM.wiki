[Ruido (Refrescamiento)](#ruido-por-refrescamiento)<br>[Ruido (ServoMotores)](#ruido-por-servo-motores)<br>[Ruido (ambos),](#ruido-por-servo-motores-y-refrescamiento)<br>[Espectro de la señal](#espectro-de-la-señal-de-medición)<br>[Filtro implementado](#filtro-implementado)<br>[Resultado](#señal-filtrada)<br>
## Acondicionamiento de señales analógicas
 
### **Acondicionamiento sensor infrarrojo**

Con la finalidad de realizar la pertinente calibración del sensor infrarrojo, se realizan una serie de pruebas a diferentes distancias con alrededor de 3 mil muestras para cada caso, y así, obtener la curva característica del sensor.
Durante la adquisición de señales entregadas por el sensor infrarrojo, se pudo observar la aparición de una señal de ancho 10 ms (0,01 segundos) y período 50 ms (0,05 segundos) aproximadamente. Ahondando en el origen de dicha señal, se encontró que el sensor infrarrojo realiza un refrescamiento con una frecuencia aproximada de 20Hz, concordante con el periodo de la señal en cuestión. A continuación, se puede observar la gráfica de la señal mencionada cuando se realiza una medición a 28 cm nominales:

### **Ruido por Refrescamiento**

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Ruido_Refrescamiento1.jpg)

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Ruido_Refrescamiento2.jpg)
<br>[Home](#acondicionamiento-de-señales-analógicas)<br>

Además de la perturbación antes mencionada, existe también una señal de ruido introducida por los servos motores de la base. Dicha señal tiene un período de 20 ms (0,02 segundos) y un ancho aproximado de 5 ms (0,005 segundos), lo que nos conduce hacia un ruido de 50 Hz. A continuación, se muestra la gráfica de la señal que incluye los dos ruidos mencionados cuando se realiza una medición a 28 cm nominales:

### **Ruido por servo motores**

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Ruido_Servos1.jpg)

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Ruido_Servos2.jpg)
<br>[Home](#acondicionamiento-de-señales-analógicas)<br>

### **Ruido por servo motores y refrescamiento**

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Ruido_RefrescamientoyServos.jpg)
<br>[Home](#acondicionamiento-de-señales-analógicas)<br>

Para dar solución a este problema de ruido, es necesaria la implementación de un filtro pasa bajas con una frecuencia de corte lo suficientemente menor a la frecuencia más baja de los ruidos implicados (20Hz). Para llevar a cabo esta tarea, se observa el espectro de la señal a analizar y así ver tanto la componente fundamental del ruido como sus armónicos. A continuación, se muestra la Transformada de Fourier de la señal en cuestión:

### **Espectro de la señal de medición**

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Acondicionamiento%20Infra/Espectro_se%C3%B1al_ruido.jpg)
<br>[Home](#acondicionamiento-de-señales-analógicas)<br>

Como se puede observar, en el origen se encuentra un impulso con amplitud infinita correspondiente a la señal DC que se pretende observar para conocer la distancia medida por el sensor infrarrojo. Además de esto, se observa una señal centrada en aproximadamente 20Hz, que corresponde al ruido causado por el refrescamiento del sensor, y también se observa una componente de 50Hz relacionada al ruido introducido por los servos motores.<br>
### Filtro implementado<br>	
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
<br>[Home](#acondicionamiento-de-señales-analógicas)<br>

A continuación, se muestra la señal un vez filtrada
### Señal Filtrada

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Filtro/Filtro.jpg)
<br>[Home](#acondicionamiento-de-señales-analógicas)<br>

Al verificar el funcionamiento del filtro, se pudo notar en las especificaciones del LM324, que la salida máxima posible sin saturar es de 3.7V cuando la alimentación es de 5V, y dicho valor puede representar un riesgo para la tarjeta DEMOQE128, por lo cual fue necesaria la implementación de un circuito de seguridad que consta de un diodo Zener con valor máximo de 3V y una resistencia de protección de 100Ω. La configuración utilizada es mostrada a continuación:

![](https://github.com/Lujano/PointCloudLM/blob/master/Informe/Filtro/proteccion.jpg)
<br>[Home](#acondicionamiento-de-señales-analógicas)<br>