# Introducción al Internet de las Cosas, Arduino y Raspberry Pi

En esta pagina encontrará los ejemplos y ejercicios que realizaremos durante el curso.

Este material se irá actualizando, a lo largo que vayamos avanzando en el curso.

## Contenido

Sesion # 1:

* [Introducción al Internet de las Cosas](Sesion1.md)

Sesion # 2: 
* [Introducción a Arduino](Sesion2.md/#introducci%C3%B3n-a-la-programaci%C3%B3n-de-arduino)

* Conceptos Basicos de Electronica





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
>Crear un pequeño circuito eléctrico, utilizando un LED, una resistencia de 220 ohm, y un boton pulsador en serie, utilizaremos la placa de Arduino UNO unicamente como fuente de energía.
>Debe calcular la corriente que pasa por el circuito, y luego medirla con un amperimetro y comparar ambos valores.

### Heramienta de simulacion de circuitos y Arduino: TINKERCAD

Para conocer la forma en que se programa la placa Arduino iniciamos utilizando una herramienta en linea de simulación de circuitos llamada Tinkercad [www.tinkercad.com](www.tinkercad.com) de Autodesk.

Tinkercad nos permite simular el funcionamiento de la placa Arduino UNO, así como la creación de circuitos utilizando componentes comunes como resistencias, pulsadores, LEDs, etc..

Ademas Tinkercad nos permite crear programas mediante la union bloques, lo cual es de mucha ayuda para comprender la logica de la programación.

NOTA: *Se recomienda colocar el idioma en ingles, ya que las traducciones de los bloques suelen ser un poco confusas.*


![Programacion por bloques](programacion_bloques.png)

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

```c++
Ejemplo salidas digitales -  Hola Mundo

// La rutina setup se ejecuta cuando encendemos el Arduino, 
// o presionamos el boton de reset:
void setup() {
  // inicializa el pin 10 como SALIDA (OUTPUT)
  pinMode(10, OUTPUT);
}

//La rutina loop se ejecuta una y otra vez, de forma infinita:
void loop() {
  digitalWrite(10, HIGH);   // Enciente el LED (voltaje HIGH)
  delay(1000);               // espera un segundo
  digitalWrite(10, LOW);    // Apaga el LED (voltaje LOW)
  delay(1000);               // espera un segundo
}

```

hola hola

