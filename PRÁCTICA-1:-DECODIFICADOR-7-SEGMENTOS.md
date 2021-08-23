# **Resumen**
### _Óscar_
_¡yay!_

# **Conceptos básicos**
### _Óscar_
_Definición de materiales_

# **Descripción**
### _Daniel_
_Qué materiales se utilizan y qué hace_

 1) Protoboard: tablero con orificios conectados eléctricamente entre sí en el interior, sirve para el armado de circuitos debido a que se pueden conectar componentes eléctricos y cables.

 2) PIC18F4550: circuito integrado programable capaz de realizar y controlar tareas programadas. 8 Bits, 48 Mhz, 32 KB, 2 KB, 40 pines.

 3) 8 switches: dispositivo utilizado para realizar una función programada al cambiar de estado (bajo a alto y viceversa).

 4) Display de 7 segmentos: dispositivo electrónico de visualización, son utilizados para representar números o letras.

 5) Resistencias de 10k ohms: componente eléctrico utilizado para reducir la cantidad de corriente que pasa a través de un conductor.

# **¿Cómo funciona?**
### _Dafne_

El propósito del programa es realizar una suma. Para lograrlo, el puerto B del PIC18F4550 funciona como entrada. Los 4 bits menos significativos  representan un operando (RB0 a RB3) y los 4 bits más significativos representan el otro (RB4 a RB7). Ambos operandos reciben números del 0 al 15 en binario, ya que están limitados a 4 bits.

Para hacer funcionar el programa, el puerto B tiene conectados switches para introducir los dos números deseados para sumarlos, es lo único que se tiene que hacer. El resultado de la suma se muestra en un display de 7 segmentos en formato hexadecimal, esto quiere decir que si la suma es mayor a 15 (0x0F), no se podrá mostrar en sólo un dígito. En este caso, se eligió mostrar un guión medio (-).

# **Resultados**
### _Dafne_
El programa se editó en _MPLAB X IDE_ y se programó en lenguaje ensamblador. Sin embargo, se utilizó el software de simulación _Proteus 8 Professional_ para visualizarlo y comprobar su correcto funcionamiento. Esto gracias a que en _Proteus_ se puede añadir el microcontrolador a un circuito para simular su funcionamiento real.

Para armar el circuito completo se utilizó el PIC18F4550, 8 resistencias de 10K ohms, una de 50 ohms, 8 switches, un display de 7 segmentos y la representación de una fuente de voltaje de 5V para simular la señal en ALTO.


# **Conclusiones**
### _Daniel_
_¿Se cumplieron los objetivos de la práctica? ¿Se presentó algún problema al usar sólo 4 pines del puerto para leer cada uno de los números? De ser
así, ¿cómo lo solucionaste?_

Los resultados de la práctica fueron satisfactorios,
