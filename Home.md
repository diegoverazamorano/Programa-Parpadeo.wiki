Laboratorio 2 Robótica
# Programa Parpadeo
En esta página exploraremos las bases de lo que es la robótica como lo es el uso de un _Arduino_, abarcando la programación y como esta realiza las acciones deseadas a través de él; para el caso más particular usaremos el programa parpadeo, el cual enciende y apaga una luz _LED_ según dispongamos nosotros.
***
## 1.- Elementos de laboratorio
En el presente apartado se describirán los elementos más complejos usados para realizar el programa parpadeo.
### a) LED
LED  (de sus siglas en ingles _Light Emitting Diode_) es un diodo de una unión P-N que permite el paso de la corriente en un solo sentido la cual, al pasar por este diodo, emite luz de un color determinado según el tipo de material del que esté hecho el semiconductor (aluminio, galio, indio, fosforo, etc).

**Funcionamiento**

La estructura de un LED se compone de dos regiones o patillas (una más larga que la otra) llamas P-N, donde N corresponde al _cátodo_ o sección negativa y P al _ánodo_ o sección positiva. Comúnmente en los diodos, estas patillas están hechas de silicio, pero en el caso de las LED estas emplean composición es distintas según el tipo de color que se desea en el LED; por ejemplo, las patillas están compuestas por _arseniuro de galio y aluminio_ (GaAIAs) para luz roja o de _nitruro de galio_ (GaN) para luz azul.

En la unión o junta de estas dos secciones o patillas se forma una barrera de potencia, la cual impide el paso de electrones desde la sección negativa hacia la positiva. Solo cuando al diodo se le aplica a ambos extremos un voltaje proveniente de una _corriente directa_ (CD) los electrones presentes en la sección negativa comienzan a cargarse negativamente hasta que tengan la suficiente energía como para romper la barrera del potencial y así posicionarse en la sección positiva. Es en este momento cuando es liberada esa energía en exceso que presenta el electrón en forma de fotón de luz.

![LED](https://www.areatecnologia.com/electronica/imagenes/polarizacion-diodo.jpg)

En la imagen anterior se puede observar que la disposición de led en la instalación determina si esta produce un efecto en el diodo. En la sección izquierda se observa que el lado negativo del LED está conectado al lado positivo de la fuente permitiendo el flujo de corriente y que éste se encienda; por otro lado, en la sección derecha, el lado positivo del LED está conectado al lado positivo, no permitiendo que ésta se encienda.

**Potencia de funcionamiento**

Para generar la diferencia de potencial necesario para que los electrones pasen de la región negativa a la positiva se debe aplicar una corriente que dependerá de varios factores inherentes al LED, los principales son: Composición de metales del cátodo y ánodo, y el color de la LED. Los rangos de generación van desde 1.7 [volts] para una LED roja de bajo brillo hasta los 4.6 [volts] para una LED azul brillante o luces LED especializadas.

* Ecuación de cálculo:

Potencia=Voltaje*Corriente

Donde:

1. Potencia: Es la potencia que consume el LED.
2. Voltaje: Depende de la composición de las patillas, la intensidad del brillo y el color de la LED.
3. Corriente: Es la corriente que pasa por el dispositivo, en este caso Arduino UNO, está definida de fábrica a 1 [Ampere] ó 1000 [miliApere]
### b) Potenciómetro
Un potenciómetro es una resistencia variable conformada por un cursor y tres terminales que se comporta como un divisor de tensión o voltaje. Esto se produce debido a que el cursor, al ser manipulado, obtiene una fracción de la diferencia de potencial total que recorre el dispositivo entre la terminal central (correspondiente al cursor) y una terminar lateral. Su función en términos mecatrónicos es la de controlar y regular la tensión que recorre los distintos aparatos o dispositivos pertenecientes al circuito conformado.
### c) SBC
De su sigla en inglés _Single Board Computer_ es una _placa computadora_ u _ordenador de placa reducida_. Se presenta como una computadora de un solo circuito cuyo diseño central corresponde a un _microprocesador_ adicional a todos los componentes de una computadora empleados en un tamaño considerablemente reducido. Directamente usamos una de estas placas de la compañía _Arduino_, la cual provee hardwares y softwares libres para facilitar  el uso de electrónica y programación en proyectos multidiciplinarios.

**Velocidad de reloj**

Todas las placas computadoras o dispositivos basados en _microprocesadores_ necesitan un _oscilador_ que permita llevar el tiempo de ejecución de las tareas programadas y necesitadas según el requerimiento del proyecto.

La compañía Arduino presenta osciladores de cuarzo que, dependiendo del modelo, varían desde los 8 [MHz] hasta los 84 [MHz], equivalentes a instrucciones ejecutadas en velocidades de 125 nanosegundos a 11,9 nanosegundos respectivamente.

## 2.- Circuito eléctrico
En este apartado se mostrará y describirá la instalación del circuito eléctrico de los componentes.

![Circuito eléctrico](https://i.ibb.co/gdxs00v/Circuito-El-ctrico.png)

Como se puede apreciar en la figura del PIN 13 (como se estipula en el código más abajo) se conecta a la linea negativa de la _protoboard_, luego se conecta una _resistencia_ hacia la linea de corriente _h_ para luego, a partir de esta linea, conectar la LED por su línea negativa. Luego se conecta el lado positivo del LED a la línea positiva de la _protoboard_ y de ahí a la terminal del Arduino UNO.
## 3.- Programas
En este apartado se mostraran los programas usados para realizar la acción de encender y apagar una luz LED.
### a) Blink o parpadeo
El presenteste programa fue extraido de los ejemplos del programa Arduino, este permite modificar el tiempo de encendido y apagado del pin 13 de la placa Arduino la cual, a su vez, cuenta con un led en dicha posición

* Código: https://github.com/diegoverazamorano/Programa-Parpadeo/blob/master/Blink.ino

***
`void setup() {`

  `pinMode(LED_BUILTIN, OUTPUT);`   > _Configura el pin 13 como una salida_

`}`

`void loop() {`

`  digitalWrite(LED_BUILTIN, HIGH);`   > _Enciende el led a un voltaje HIGH, valor=255_

`  delay(500);`                        > _Tiempo en milisegundos 500ms=medio segundo_

`  digitalWrite(LED_BUILTIN, LOW);`    > _Apaga el led a un voltaje LOW, valor=0_

`  delay(2000);`                       >  _Tiempo en milisegundos 2000ms=2 segundos_

`}`
***
### b) Blink Con Cambio De Intensidad
El presente programa permite modificar el tiempo de encendido y apagado del pin 13 de la placa Arduino la cual, a su vez, cuenta con un led en dicha posición. Ademas cambia el valor de la intensidad de la luz modificando la variable i.
* Código: https://github.com/diegoverazamorano/Programa-Parpadeo/blob/master/Blink_Con_Cambio_De_Intensidad.ino
***
`int i;`                              > Declarar variable entera i

`void setup() {`                      > Configura el pin 13 como una salida

`  pinMode(LED_BUILTIN, OUTPUT);`

`}`

`void loop() {`

`for(i=1;i<255;i++){`

`  digitalWrite(LED_BUILTIN, i);`   > Enciende el led a un voltaje i=1 y aumenta hasta 255

`  delay(5);`                       > Tiempo en milisegundos entre cada iteracion

`  }`

`  delay(500);`                      > Tiempo en milisegundos 500ms=medio segundo

`  digitalWrite(LED_BUILTIN, LOW);`  > Apaga el led a un voltaje LOW, valor=0

`  for(i=255;i>0;i--){`

`  digitalWrite(LED_BUILTIN, LOW);`  > Disminuye intensidad desde i=255 hasta i=0

`  delay(5);`                        > Tiempo en milisegundos entre cada iteracion

`  }`

`  delay(2000);`                      > Tiempo en milisegundos 2000ms=2 segundos

`}`
***
### c) Blink Con Cambio De Intensidad Y Potenciómetro
El presente programa permite modificar el tiempo de encendido y apagado del pin 13 de la placa Arduino el cual, a su vez, cuenta con un led en dicha posición. Ademas cambia el valor de la intensidad de la luz modificando la variable i.
* Código: https://github.com/diegoverazamorano/Programa-Parpadeo/blob/master/Blink_Con_Cambio_De_Intensidad_Y_Pontenci_metro.ino
***
`int i;`                              > Declarar variable entera i

`int pushButton = 2;`                 > Declarar variable entera pushButton

`void setup() {`
  
`  pinMode(LED_BUILTIN, OUTPUT);`     > Configura el pin 13 como una salida

`  Serial.begin(9600);`               > Inicia comunicacion a 9600 bits por segundo

`  pinMode(pushButton, INPUT);`       > Configura el pin pushButton como una entrada
  
`}`

`void loop() {`

`for(i=1;i<255;i++){`

`  digitalWrite(LED_BUILTIN, i);`     > Enciende el led a un voltaje i=1 y aumenta hasta 255

`  int buttonState = digitalRead(pushButton);` > Lee el pin de entrada

`  Serial.println(buttonState);`              > Muestra la lectura en el monitor serie

`  delay(5);`                         > Tiempo en milisegundos entre cada iteracion

`  }`

`  delay(500);`                       > Tiempo en milisegundos 500ms=medio segundo

`  digitalWrite(LED_BUILTIN, LOW);`   > Apaga el led a un voltaje LOW, valor=0

`  for(i=255;i>0;i--){`

`  digitalWrite(LED_BUILTIN, LOW);`    > Disminuye intensidad desde i=255 hasta i=0

`  int buttonState = digitalRead(pushButton);` > Lee el pin de entrada

`  Serial.println(buttonState);`               > Muestra la lectura en el monitor serie

`  delay(5);`                         > Tiempo en milisegundos entre cada iteracion

`  }`

`  delay(2000);`                      > Tiempo en milisegundos 2000ms=2 segundos

`}`
***