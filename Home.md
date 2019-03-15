# PIXEL KIT

![](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/pixel_creado.png)

***
## Integrantes
+ Harold Nicolás Riascos Molina (hnriascosm@unal.edu.co)
+ Nicolás Tulay Rincón (ntulayr@unal.edu.co)
+ Edwin Aristides Yara Sandoval (eayaras@unal.edu.co)
+ Daniel Antonio Clavijo Sierra (daclavijos@unal.edu.co)
+ Maria Camila Teresa Abril (mtabrilb@unal.edu.co)
+ Daniel Alejandro Rodriguez Chavez(daarodriguezcha@unal.edu.co)

***
## Introducción

Cifras alarmantes sugieren que el 48% total de la población mundial hace uso constante de dispositivos móviles, de ese segmento de la población 78% son jóvenes. El uso excesivo de dispositivos móviles en personas jóvenes, especialmente en niños en proceso de crecimiento, puede desembocar en déficit de atención, falta de sueño y en efectos negativos persistentes en el desarrollo del lenguaje, en la habilidad para leer y en la memoria a corto plazo. Por esto nace la idea de desarrollar un juguete didáctico que permita a los niños desarrollar su creatividad mientras se acercan al mundo de la tecnología de una manera segura.

***
## ¿Qué es?
**PIXEL KIT** es un tablero de diseño electrónico interactivo en el que el niño podrá disponer de una amplia gama de colores para hacer dibujos punto a punto mediante la introducción de tubos transparentes en una rejilla iluminada por un panel de leds multicolor, de esta manera el niño podrá desarrollar su creatividad y motricidad fina de manera simultánea

***
## Descripción

El dispositivo consta de un tablero con una cuadrícula diseñada para introducir pequeños cilindros de acrílico transparentes, detrás de la cual se tendrá una matriz de leds RGB. Antes de ingresar cada cilindro el niño tiene la opción de seleccionar el color con el que desea que este sea iluminado, de forma que al ingresar el cilindro el tablero lo detecte y encienda de inmediato el led en el color deseado, permitiéndole de esta manera hacer cualquier diseño que desee. Además se tendrá la opción de exportar el diseño hecho por el niño a un formato para impresión.

![Pixel Kit](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/pixel.png)

El pixel Kit desarrollado como prototipo consta de un panel de 64 leds RGB.

***
## Especificaciones

### Componentes

* **WS2812B LEDs:**

Son LEDs que disponen de lógica integrada, por lo que es posible variar el color de cada LED de forma individual.

![](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/cinta_led.jpg)

Cada LED dispone de un integrado que almacena 3 bytes, que corresponden con los 3 colores del RGB. Cuando un LED recibe un flujo de bytes, almacena los últimos bytes recibidos y trasmite los demás al siguiente LED. Finalmente, con una señal de “resetcode” cada LED muestra el último valor almacenado.

La transmisión de 0 y 1 se realiza mediante señales pulsadas temporizadas.

- Un 0 se realiza por un pulso HIGH de 0,35 us, seguido de un periodo LOW de 0,9.
- Un 1 se realiza por un pulso HIGH de 0,9us y LOW 0,35us.
- El “resetcode” se manda como una señal LOW de 50us.

![Transmisión de información](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/arduino-ws2812b-funcionamiento.png)

* **Registro Paralelo Serial 74HC165**

Es un shift register de 8 bits el cual puede ser configurado como un serial-in,
serial-out (SISO) o parallel-in, serial-out (PISO). El comportamiento SISO se obtiene cuando las
entradas Shift/Load esta en “high” (equivalente a que el shift register no se encuentre procesando
las entradas en paralelo) y el clock enable este en “low” (equivalente a que el integrado este
sincronizado con el reloj); a su vez el comportamiento PISO se logra al tener la entrada Shift/Load
en “low” y el clock enable en “high” durante el periodo de adquisición de datos y luego en “low”
durante el proceso de trabajo.

Este registro de desplazamiento se utiliza para poder sensar los 64 interruptores de posición del Pixel Kit (a través de una única entrada en la tarjeta de control), que determinan donde se ingresa un tubo acrílico para poder iluminar el led correspondiente.

![74HC165 configuración PISO](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/74hc165.png)

* **Encoder Rotativo**

Un encoder rotativo es un dispositivo de amplio uso y de fácil adquisición, que permite determinar la posición y velocidad angular de un accionamiento, y registrar la medición desde un procesador.
Este tipo de encoder rotativo es un dispositivo incremental que proporciona un pulso digital cada vez que el encoder gira un determinado ángulo. El número de pulsos por vuelta depende del encoder empleado, siendo habitual 256 pulsos/vuelta.
Internamente, el encoder está formado por 2 escobillas que se deslizan sobre una pista de metálica con divisiones. Al girar el eje, una pequeña bola metálica cierra el contacto, actuando como un pulsador.
Normalmente disponen de dos salidas formando un sistema equivalente a disponer dos pulsadores (Canal A y B). Estos pulsadores están desplazados uno respecto al otro, formando lo que se denomina un encoder en cuadratura.
En un encoder en cuadratura existe un desfase entre ambos sensores de forma que la señal que producen está desplazada 90º eléctricos.
La ventaja de los encoder en cuadratura es que, además de detectar la posición y la velocidad, permiten determinar el sentido de giro.Si se toma como origen de eventos los flancos de subida o bajada del Canal A. Al girar en el sentido CW, se producirán los eventos t0, t1, t2, t3… tn. Si en estos eventos se mira el Canal B,la señal A es siempre inversa al Canal B. Si invertimos el sentido de giro, e igualmente tomamos como referencia los flancos de bajada o subida del Canal A, vemos que en los instantes (t0, t1, t2, t3… tn) la señal del Canal A y B son siempre idénticas.

![Salidas Encoder](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/encoder.png)

* **Tratamiento Anti-Rebote**
Con el uso del dispositivo Encoder, se acarrea un inconveniente proviniente del mismo dispositivo. Durante el giro del encoder, se presenta una elevacion en el voltaje de las salidas A y B que se mantienen durante un intervalo de tiempo, pero al inicio de este intervalo hay una perturbaciones que prevalencen brevemente, mostrando lecturas erroneas que entorpecen la medida, y siendo necesarios tener esta informacion desde que se recibe para determinar la direccion de giro, debe "tratarse" la señal.
Para esto, se hace una correccion dentro de la recepcion de este dato por el Whisbone, el cual se conoce como Anti-Rebote (Debouncer). Esta correccion consiste en tomar el primer flanco de subida generado por cada salida y hacer un conteo esperando a que vuelva al nivel bajo logico. De esta manera, se toma el primer flanco de subida registrado al instante y con cada uno se hace la comparacion respectiva para el adecuado uso.

* **Módulo Wi-Fi ESP-8266 ESP-1**
Es un módulo de micro-controlador, especializado para hacer uso de una antena de Wi-Fi y su protocolo, haciendo comunicación serial, en este caso, del protocolo UART que integra el microprocesador LM32. Está programado con comandos AT, a partir de un archivo de configuración en Python y en el bash de la terminal de Ubuntu. Trabaja a una taza de entrega de datos de 115200 baudios, configurados con una red fija, en este caso, la red de la universidad Nacional de Colombia. Cuenta con una alimentación de requerimiento de 3.3 V, un _Chanel Power_ se mantiene conectado en 1, para mantenerlo habilitado, mientras un pin de _Reset_ se mantiene en 0, para garantiza el mantenimiento de configuración. La comunicación que espera garantizarse, se da a partir de cuál pin GPIO sería conectado en 1, mientras el otro se mantiene en 0. Con GPIO0 puesto a alimentación y GPIO2 a tierra, se garantiza trabajar a partir del protocolo SPI, mientras en el caso opuesto se garantiza trabajar con UART. Para lo configuración, tanto GPIO0 como GPIO2, se omiten en la conexión. Igualmente, en la configuración previa, _Reset_ se omite. Finalmente, la conexión Tx, que resulta siendo para transmisión de la señal, se conecta a Rx que es la recepcion de la señal de un convertidor de USB a TTL, que garantizará la comunicación serial con el computador, y el pin Rx, resulta teniendo una conexión similar al Tx pero con propósitos opuestos, es decir, de recepción.

![Pin-Out Módulo Wi-Fi ESP-1](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/esp-x.png)

***
### Diagrama de conexión y circuitos

A continuación se muestra el circuito de conexión del registro de desplazamiento 74HC165. P88, P93, P95 representan la conexión con los pines de la tarjeta de desarrollo MATRIX CREATOR. Q7 puede ir conectado a l pin DS (entrada serial) de otro registro de desplazamiento, dando la posibilidad de leer mas sensores(botones), o al pin P99 de la MATRIX, en caso de ser el ultimo registro que se conecta en el arreglo. Poniendo 8 registros de desplazamiento en serie se leen los 64 pulsadores de detección del Pixel Kit.

![](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/registro-desplazamiento-circuito.png)

***
### Funcionalidad del sistema del Pixel Kit
![Diagrama de Flujo](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/Diagrama%20en%20blanco.png)

***
### Planteamiento de Funcionamiento del RTOS
Se busca hacer una RTOS la cual tiene 2 puntos de prioridad las cuales son mantener la interfaz de usuario estable y cumplir el proceso una vez iniciado. Las cules se plantean con procesos de verificación, estos seran implementados antes de que se ejecuten los cambios.

![RTOS](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/RTOS.png)

+ f_interfaz: Es la fase de la interfaz gráfica del usuario, la cual es la prioridad mantener, antes de hacer cualquier proceso.
+ f_proceso: Una vez tomada la decisión, la prioridad es el proceso, así se arrepienta el usuario en algún momento, una vez termine el proceso, el usuario puede hacer el cambio, por ello, esta tarea tendrá la mayor prioridad, una vez se habilite.
+ taskDone: variable interna y de entendimiento con el proceso que permite corroborar el orden que requerirá el flujo de prioridades.

***
### Mapa de Memoria de Perifericos
![Diagrama de Flujo](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/Mapa%20de%20Memoria.png)



***
### Control de componentes

#### Control de Leds
La siguiente máquina de estados muestra la forma en la que se realiza el control de la escritura de los 64 leds del panel de Pixel Kit

![Máquina de estados para controlar los Leds RGB](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/controlled.png)

+ READY: Estado de reposo y reinicio del módulo.
+ READ: Toma el color enviado por software y evalúa su valor para establecer un valor de timer para generar una señal con un ciclo útil especifico.
+ H0, H1: Estados de señal en alto por el tiempo determinado anteriormente en timer, al terminar su proceso definen un nuevo valor de timer que será usado en el estado L1.
+ L1: Estados de señal en nivel bajo durante el tiempo determinado anteriormente en timer.
+ COUNT: Cuenta los leds que se han recorrido, se decide si se acaba el proceso o si es necesario repetir los pasos anteriores.
+ RESET: Pone en espera la máquina de estados, al terminar envía una señal de done, pone en 0 el timer y pone la cuenta de leds en 0.

#### UART

Y a continuación se muestra el control de estado de transmisión y recepción para el UART

![Control Rx](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/EstadosTx.png)

+ IDLE: Estado de transmisión en el que mantiene la UART.
+ START: inicio para la transmisión.
+ DATA: Estado de _ocupado_ transmitiendo.
+ STOP: Cese de transmisión.

![Control Rx](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/EstadosRx.png)

+ IDLE: Estado de recepción en el que mantiene la UART.
+ START: inicio para la recepción.
+ DATA: Estado de _ocupado_ en recepción.
+ STOP: Cese de recepción.

#### Control Registros de Desplazamiento
Para determinar en que secciones de la matriz de sensores se introduce un pixel acrílico se utiliza la siguiente máquina de estados para controlar el registro de desplazamiento.

<img src="https://github.com/NicolasRiascos/Pixel-Kit/blob/master/lectura_posiciones.png" width="500">

+ READY: Estado de reposo y reinicio del módulo.
+ CARGA: Estado en el que se cargan los datos de las entradas paralelas al registro de desplazamiento, para ello la señal de Shift/Load se pone en 0 y el clock enable se pone en 1.
+ CARGA2: Estados que termina la carga de datos paralelos y establece el número de posiciones a leer.
+ CLOCK_UP-CLOCK_DOWN: Estados para control de la señal de clock que se envía al integrado.
+ LECTURA: Estado para tomar la entrada proveniente del integrado y almacenarla en un registro en el que la posición con el numero de sensor.
+ RESET: Reinicio de las posiciones a leer el clock enable s pone en 1.


***
### Piezas de corte

![](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/corte_laser.png)



***
## Pruebas de funcionamiento
En el video se muestra el funcionamiento de las máquinas de estados para el control de los LEDs y del regirtro de desplazamiento, también se muestra el funcionamiento de la lectura del encoder. Como se ve con el encoder se selecciona el color con el que se desea iluminar los leds y luego con los pulsadores se eligen los LED a iluminar.

![Prueba selección de color y de posición](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/prueba-com%E1%B9%95leta.gif)


![Tablero Pixel Kit](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/Pixel_funcionando%20(1).gif)

## Simulaciones
En esta simulación se pueden observar las señales de control de carga de datos paralelos del registro de desplazamiento 74HC165 (ce y pl) y la posterior lectura de los datos que se ingresan, lo cuales se almacenan en el registro asignación

![Simulación Modulo Read_buttons](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/simulacion_botones.png)

![Simulación Modulo Control_leds](https://github.com/NicolasRiascos/Pixel-Kit/blob/master/simulacion_led.png)
