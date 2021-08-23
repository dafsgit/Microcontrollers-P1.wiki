# **Resumen**
El objetivo principal de esta práctica era implementar un sistema que permitiera decodificar un número binario de 8 bits para ser mostrado gráficamente por un digito en un display de 7 segmentos. Para la realización de este sistema se realizó un código en lenguaje ensamblador escrito en el entorno _MPLAB X IDE_. Aquí se realizó un sumador de dos números de 4 bits los cuáles estaban asignados como entrada en el puerto B del microcontrolador. Estos números que eran insertados por medio de switches tenían un rango de 0 a 15 en decimal, por lo tanto, la suma de ambos números podía resultar entre 0 y 30, pero debido a la presencia de un único display el resultado de la suma también se vería limitado a ‘F’ en hexadecimal. Para cualquier resultado que sobrepasara el límite se indicaría con un guion medio (-). Finalmente fue utilizado el software de simulación _Proteus_, cargando el programa en el PIC18F4550 y realizando las conexiones pertinentes. De esta forma pudimos comprobar el correcto funcionamiento del programa, ya que todas las posibles combinaciones en las sumas nos imprimían los resultados esperados en el display.

# **Conceptos básicos**
### _Lenguaje ensamblador_
Lenguaje de bajo nivel que constituye una representación directa del _código máquina_ legible para personas. Es un código escrito para ser utilizado en microprocesadores.

### _PIC18F4550_
Es un circuito integrado programable capaz de poder realizar y controlar tareas en repetidas veces. El MCU cuenta con 8 Bits, 48 MHz, 32 KB, 2 KB, 40 Pines y pertenece a la familia de microcontroladores PIC18 de _Microchip_.

### _MPLAB X IDE_
Editor IDE gratuito destinado para desarrollar, configurar, depurar y calificar diseños integrados para la mayoría de los microcontroladores, microprocesadores y controladores de señales digitales de Microchip.

### _Proteus Design Suite_
software de captura de esquemas, simulación y auto-ruteado, capaz de simular en tiempo real sistemas completos basados en microcontrolador.

# **Descripción**
### _Daniel_
_Qué materiales se utilizan y qué hace_

 1) Protoboard: tablero con orificios conectados eléctricamente entre sí en el interior, sirve para el armado de circuitos debido a que se pueden conectar componentes eléctricos y cables.

 2) PIC18F4550: circuito integrado programable capaz de realizar y controlar tareas programadas. 8 Bits, 48 MHz, 32 KB, 2 KB, 40 pines.

 3) 8 switches: dispositivo utilizado para realizar una función programada al cambiar de estado (bajo a alto y viceversa).

 4) Display de 7 segmentos: dispositivo electrónico de visualización, son utilizados para representar números o letras.

 5) Resistencias de 10k ohms: componente eléctrico utilizado para reducir la cantidad de corriente que pasa a través de un conductor.

# **¿Cómo funciona?**
### _Dafne_

El propósito del programa es realizar una suma. Para lograrlo, el puerto B del PIC18F4550 funciona como entrada. Los 4 bits menos significativos  representan un operando (RB0 a RB3) y los 4 bits más significativos representan el otro (RB4 a RB7). Ambos operandos reciben números del 0 al 15 en binario, ya que están limitados a 4 bits.

Para hacer funcionar el programa, el puerto B tiene conectados switches para introducir los dos números deseados para sumarlos, es lo único que se tiene que hacer. El resultado de la suma se muestra en un display de 7 segmentos (conectado al puerto D) en formato hexadecimal, esto quiere decir que si la suma es mayor a 15 (0x0F), no se podrá mostrar en sólo un dígito. En este caso, se eligió mostrar un guión medio (-).


![](https://github.com/dafsgit/Microcontrollers-P1/blob/main/images/puertos_bits.png)

# **Resultados**
### _Dafne_
El programa se editó en _MPLAB X IDE_ y se programó en lenguaje ensamblador. Sin embargo, se utilizó el software de simulación _Proteus 8 Professional_ para visualizarlo y comprobar su correcto funcionamiento. Esto gracias a que en _Proteus_ se puede añadir el microcontrolador a un circuito para simular su funcionamiento real.

Para armar el circuito completo se utilizó el PIC18F4550, 8 resistencias de 10K ohms, una de 50 ohms, 8 switches, un display de 7 segmentos y la representación de una fuente de voltaje de 5V para simular la señal en ALTO.

![](https://github.com/dafsgit/Microcontrollers-P1/blob/main/images/vista.png)

Al cargar el hexadecimal generado por _MPLAB X_, lo único que queda es probar la práctica. Con este propósito, se introdujeron diferentes valores en el puerto B para observar la salida en el display de 7 segmentos.

Los primeros valores fueron 3 y 8, cuya suma debe dar 11, que se representa con una "b" en el display.

b'1000' + b'0011' = b'1011' = hex'b' = dec'11'

![](https://github.com/dafsgit/Microcontrollers-P1/blob/main/images/suma_3_8_b.png)

Después se probó con 2 y 7, cuya suma debe dar 9.

b'0111' + b'0010' = b'1001' = hex'9' = dec'9'

![](https://github.com/dafsgit/Microcontrollers-P1/blob/main/images/suma_2_7_9.png)

Por último, para comprobar que funciona hasta el 15, se realizó la suma de 8 y 10, que debería resultar en un "-" en el display. Esto sucede porque el resultado de la suma (18) es mayor que 15.

b'1010' + b'1000' = b'10010' = hex'12' = dec'18'

![](https://github.com/dafsgit/Microcontrollers-P1/blob/main/images/suma_8_10_guion.png)

Cabe resaltar que al realizar varias comprobaciones de este tipo para obtener todos los dígitos del 0 a F, ninguna operación o representación resultó en un error. Esto significa que el programa es correcto, pues si hubiera algún defecto en el código, el display no se hubiera comportado como era esperado, no dibujando el dígito correcto.

# **Conclusiones**
### _Daniel_
_¿Se cumplieron los objetivos de la práctica? ¿Se presentó algún problema al usar sólo 4 pines del puerto para leer cada uno de los números? De ser
así, ¿cómo lo solucionaste?_

Los objetivos de la práctica se cumplieron en su totalidad, pero caben resalatar algunos factores importantes con los que nos encontramos durante el desarrollo. El primer factor es el de el corrimiento de los 4 bits más significativos de una de nuestras variables, inicialmente utilizamos la instrucción RRNCF, la cual recorre los bits un espacio a la derecha, lo que requería repetir la instrucción 4 veces; posteriormente descubrimos una instrucción que cumplía la misma función con un solo uso, SWAPF, cuyo objetivos es intercambiar de lugar los 4 MSB con los 4 LSB.
El segundo factor fue que no estábamos especificando a qué registro queríamos mover nuestras variables con la instrucción MOVF, pues inicialmente no lo estábamos especificando.

Debido a lo anterior, concluímos que:
 1) Vale la pena investigar si existen instrucciones en lenguaje ensamblador que nos faciliten y/o optimicen la construcción del programa.
 2) Debemos ser más conscientes de los operandos utilizados en las instrucciones, y lo que implican.
