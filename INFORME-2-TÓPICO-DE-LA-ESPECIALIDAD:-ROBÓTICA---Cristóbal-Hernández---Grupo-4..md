### Cristóbal Hernández Valenzuela, Grupo 4.

# Resumen

En el siguiente informe se presentan los resultados obtenidos de la experiencia 2 de laboratorio de tópicos de la especialidad, en que se empezó a utilizar montajes con Arduino, protoboard y LED, entre otras cosas. Se realizaron dos programas para un mismo montaje con la finalidad de hacer que la Luz LED se comportase de distinta manera. Además se contestan las preguntas solicitadas.

# Procedimiento experimental

Para el montaje experimental se utilizó el software de arduino, una placa Arduino UNO, cables, una resistencia, un LED y una Protoboard.

Para el ensamblaje se conecta desde GND hasta la zona negativa de la protoboard. Posteriormente se conecta una terminal de la resistencia con esta zona negativa y la otra terminal directo en la zona de trabajo central, específicamente, en la fila 3. En esta misma fila se debe ubicar el ánodo del LED, mientras que el cátodo en la fila siguiente (fila 4). Desde esta fila 4 se conecta directamente con un cable al Arduino en el Pin 13 para cerrar el circuito. 

En el software de Arduino se busca el programa BLINK, que será necesario para correr este montaje, y se le hacen las modificaciones necesarias según los pines a los que está conectado el circuito. El resultado final se ve como se muestra en las imágenes 1 y 2, donde se puede ver el LED encendido (figura 1) y apagado (figura 2)además del diagrama de potencia (figura 3).

![Figura 1: encendido](https://user-images.githubusercontent.com/56276136/66928429-bd20ee00-f007-11e9-98cf-4e02a165d132.jpg)

Figura 1: encendido

![Figura 2: apagado](https://user-images.githubusercontent.com/56276136/66928154-526fb280-f007-11e9-8112-628ff697e6f5.jpg)

Figura 2: Apagado

![diag de pot](https://user-images.githubusercontent.com/56276136/66942911-7986ae00-f020-11e9-8ace-93a10c7d7265.jpg)

Figura 3: Diagrama de potencia

Para el segundo programa, se utiliza el mismo circuito previamente descrito, pero se modificarán los parámetros en el software Arduino añadiendo un ciclo FOR, con la intención de que la luz LED se encienda y apague cada vez más rápido.

El código se puede ver en el siguiente link: https://github.com/CristobalHernandez23/sircrstbl/blob/master/lab2-2

# Sección de preguntas

## ¿Qué es un Diodo?

Es un dispositivo semiconductor que permite el paso de la corriente sólo en una dirección (https://www.ecured.cu/Diodo)

## ¿Qué es un LED?

El LED (Light Emitting Diode) o diodo emisor de luz de estado sólido es un tipo especial de semiconductor, cuya característica principal es convertir en luz la corriente eléctrica de bajo voltaje que atraviesa su chip.

## Potencia de funcionamiento de un LED

La potencia de un LED varía según el color que emita, y el parámetro que varía es el voltaje que requiere para funcionar. De esta forma, uno rojo de bajo brillo necesita 1.7 [V], Rojo de alto brillo, alta eficiencia y baja corriente	
1.9 voltios, naranja y amarillo 2 V, verde 2.1 [V] blanco brillante, verde brillante y azul [3.4 V] (https://es.wikipedia.org/wiki/Circuito_de_LED)

## Velocidad del reloj Arduino

El impulso lo genera un cristal de cuarzo que vibra cuando se le aplica una corriente eléctrica. A esto se le denomina efecto piezoeléctrico inverso. La forma del cristal de cuarzo del reloj se suele asemejar a un diapasón. La mayoría de las veces, la frecuencia es de 32.768 Hz, es decir, muchísimo mayor que la de un reloj mecánico. Por eso los relojes de cuarzo son considerablemente más precisos.

Un circuito divide la frecuencia entre dos hasta que se alcanzan intervalos de un segundo. Este es el motivo por el que el segundero se mueve una vez por segundo. Si el reloj no es de agujas, en la mayoría de los casos una pantalla LCD se encarga de indicar la hora en formato digital.https://www.chrono24.cl/magazine/cual-es-la-diferencia-entre-los-relojes-de-cuarzo-y-los-mecanicos-p_31013/#gref
