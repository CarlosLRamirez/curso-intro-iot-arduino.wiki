# Introducción al Internet de las Cosas

## ¿Que es IoT / IoE?

**Internet de las cosas (IoT):** Es la red de dispositivos físicos, vehículos y otros elementos integrados con electrónica, software, sensores, actuadores y conectividad de red que permiten a estos objetos recopilar e intercambiar datos. (Wikipedia)

**Internet de Todo:** consiste en reunir personas, procesos, datos y cosas para conseguir que las conexiones de red sean más pertinentes y valiosas que nunca, convirtiendo la información en acciones que creen nuevas capacidades, experiencias más ricas y oportunidades económicas sin precedentes para las empresas, las personas y los países”, (Cisco, 2013).

## ¿Porque necesitamos el IoT/IoE?
* Queremos recibir más datos
* Queremos controlar cosas
* Queremos automatizar todo
* Queremos hacer cosas más rápido
* Queremos tomar mejor decisiones

## ¿Donde encontramos el IoT?

![](IoT%20Fields.png)

## Componentes de IoT
* Sensor
* Controlador
* Actuador
---

# Introducción a la programación de Arduino

## ¿Qué es Arduino?

* Plataforma open-source (codigo abierto) para la creación de proyectos electrónicos mediante hardware y software.
* Tarjeta de Desarrollo basada en Microcontrolador.
* Se utiliza un Software de Desarrollo (Arduino IDE).
* Fácil de programar (C++ simplificado)
* Entradas/Salidas (sensores y actuadores)
* Gran cantidad de librerias disponibles
* En varias presentaciones: Arduino UNO el más popular.

![](https://a.pololu-files.com/picture/0j7808.1200.jpg?810c5e85aeb9493d9ec9fed8abe68464)

## Placa de Arduino Uno

La arduino Uno es una placa de desarrollo basada en un microcontrolador Atmega328. Tiene 14 pines de entrada/salida digital (de los cuales 4 pueden ser utilizados para salidas PWM), 6 entradas análogas, un resonador cerámico de 16 MHz, un conector para USB tipo hembra, un Jack para fuente de Poder, un conector ICSP y un botón reset.

**Características técnicas:**

|Placa de desarrollo|ARDUINO UNO|
|------------------|------------------|
| Microcontrolador | ATmega328P       |
| Tensión de funcionamiento | 5V               |
| Voltaje de entrada (recomendado) | 7-12V            |
| Voltaje de entrada (límite) | 6-20V            |
| Digital pines I/O | 14 (de los cuales 6 proporcionan una salida PWM) |
| PWM digital pines I/O | 6                |
| Pines de entrada analógica | 6                |
| Corriente DC por Pin I/O | 20mA             |
| Corriente DC para Pin 3.3V | 60mA             |
| Memoria flash    | 32KB ATmega328P de los que 0,5 KB son utilizados por el gestor de arranque |
| SRAM             | 2KB ATmega328P   |
| EEPROM           | 1KB ATmega328P   |
| Velocidad de reloj | 16 MHz           |
| Longitud         | 68,6 mm          |
| Anchura          | 53,4 mm          |
| Peso             | 25 g             |

**Diagrama de pines**

![](Arduino-UNO-pines.jpg)

**Diagrama de completo**

![](arduino-Pinout.jpg)

----

## Conceptos básicos de electrónica 

### El circuito eléctrico

![](Circuito%20Electrico.png)

### Voltaje, Corriente y Resistencia
    
**Voltaje** se define como la cantidad de energía potencial entre dos puntos de un circuito. Uno punto tiene más carga que otro. La diferencia de carga entre los puntos se llama voltaje. El voltaje de mide en Voltios (V).

**Corriente** es la tasa con la que fluye la carga. La corriente electrica se mide en Amperios (A).

**Resistencia** es la tendencia de resistir el flujo de carga (corriente) de un materialLa resistencia se mide en Ohms (Ω)

![](Volt%20Amp%20Ohm.jpg)

## La Ley de Ohm

El voltaje, la corriente y la resistencia estan relacionadas mediante la ley de Ohm

![](https://www.electronics-tutorials.ws/wp-content/uploads/2018/05/dccircuits-dcp23.gif)

V= voltaje, I= corriente, R= resistencia

## Señal Digital Vs. Señal Analógica

Una señal Digital unicamente puede tener dos estados o dos valores, por ejemplo estos estados pueden ser "Encendido" o "Apagado", "Abierto" o  "Cerrado", "ON" o "OFF", "Verdadero" o "Falso", generalmente los representamos con los digitos 1 y 0, los cuales llamamos *bits*.

Una señal Analógica, puede tomar cualquier valor existente dentro de un rango determinado, por ejemplo son valores analógicos, la temperatura, el peso, la intensidad de la luz, la velocidad de un vehiculo, etc.

![](analog%20vs%20digital.png)

## Uso del Protoboard

![](http://1.bp.blogspot.com/_aiR9rtM3pn4/S7-7-00AqzI/AAAAAAAAAE0/KsKB3jdUKZ0/s1600/protoboard.bmp)


## Codigo de colores de las Resistencias

![](codigo%20colores.png)


>EJERCICIO
>
>Crear un pequeño circuito eléctrico, utilizando un LED, una resistencia de 220 ohm, y un boton pulsador en serie, utilizaremos la placa de Arduino UNO unicamente >como fuente de energía.
>Debe calcular la corriente que pasa por el circuito, y luego medirla con un amperimetro y comparar ambos valores.`

```plaintext
EJERCICIO

Crear un pequeño circuito eléctrico, utilizando un LED, una resistencia de 220 ohm, y un boton pulsador en serie, utilizaremos la placa de Arduino UNO unicamente >como fuente de energía.
Debe calcular la corriente que pasa por el circuito, y luego medirla con un amperimetro y comparar ambos valores.
```






---
### Heramienta de simulacion de circuitos y Arduino: TINKERCAD

Para conocer la forma en que se programa la placa Arduino iniciamos utilizando una herramienta en linea de simulación de circuitos llamada Tinkercad [www.tinkercad.com](www.tinkercad.com) de Autodesk.

Tinkercad nos permite simular el funcionamiento de la placa Arduino UNO, así como la creación de circuitos utilizando componentes comunes como resistencias, pulsadores, LEDs, etc..

![](arduino%20tinkercad.png)

Ademas Tinkercad nos permite crear programas mediante la union bloques, lo cual es de mucha ayuda para comprender la logica de la programación.

NOTA: *Se recomienda colocar el idioma en ingles, ya que las traducciones de los bloques suelen ser un poco confusas.*


![](programacion_bloques.png)

>  **EJERCICIO**
>   
>  Abrir una cuenta en Thinkercad y crear el eprimer circuito y programa de Arduino: Encender y Apagar un led (Hola Mundo)

> **EJERCICIO**
>  
> Crear un circuito y programa que encienda y apague dos led de forma alterna, es decir; enciende uno, apaga otro, apaga el primero, enciende el segundo, sucesivamente.


##  Preparación para iniciar con la placa Arduino

* Descargar e Instalar el Software [Arduino IDE ](https://www.arduino.cc/en/Main/Software)
* Conectar el Arduino con el cable USB
* Instalar drivers (si fuera necesario)
* Verificar placa con Arduino IDE

## Salidas Digitales

EJEMPLO: Hola Mundo con Arduino (Parpadeo de un Led)
Nuestro primer ejemplo en Arduino, será el tradicional Hola Mundo, en programación de HW esto consiste en encender y apagar un LED.

Circuito
![](https://user-images.githubusercontent.com/8517951/31855389-8f48ba48-b667-11e7-95c1-ef61da981ad1.png)

Codigo (Sketch)

`// La rutina setup se ejecuta cuando encendemos el Arduino, `
`// o presionamos el boton de reset:`
`void setup() {`
  `// inicializa el pin 10 como SALIDA (OUTPUT)`
  `pinMode(10, OUTPUT);`
`}`

`//La rutina loop se ejecuta una y otra vez, de forma infinita:`
`void loop() {`
  `digitalWrite(10, HIGH);   // Enciente el LED (voltaje HIGH)`
  `delay(1000);               // espera un segundo`
  `digitalWrite(10, LOW);    // Apaga el LED (voltaje LOW)`
  `delay(1000);               // espera un segundo`
`}`





