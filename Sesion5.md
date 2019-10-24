
# Arduino: Puerto Serial

En la Ejemplo anterior enviamos los datos analogicos leidos por el Arduino hacia la PC por medio del puerto serial, ahora vamos a aprender más cosas sobre el puerto serial, por ejemplo como recibir en mensaje enviado desde la PC para controlar cosas como el encendido de un LED.

## Envio de datos por el puerto serial

En el ejemplo de entrada analógicos, enviamos el valor leido por un pin de entrada analógico hacia el puerto serial, y lo observamos desde nuestra computadora por el monitor serie que viene incluido en el Arduino IDE.

### Ejemplo

El siguiente ejemplo, enviamos los numeros del 1 al 20 por el puerto serial, y luego volvemos a comenzar la cuenta.

Tambien veremos el uso del ciclo "for".

#### Conexion (Circuito)

En este caso no es necesaria ninguna conexión, mas que el Arduino conectado a nuestra computadora con el cable USB.

#### Programa (bloques)

![](cuenta-puerto-serie-bloques.png)

#### Programa (codigo)

```cpp
//variable "cuenta": nos sirve para llevar la cuenta del numero a imprimir por el puerto serie
int cuenta = 0;

//variable "counter": variable interna utilizada en el ciclo for
int counter;

void setup()
{ 
  //Siempre se debe inicializar el puerto, e indicar la velocidad, en este caso a 9600 bits por segundo
  Serial.begin(9600);

}

void loop()
{
  Serial.println("Hola, empezare a contar de 1 a 20");
  delay(300); //Espera de 300 millisecond(s)
  cuenta = 1;
  for (counter = 0; counter < 20; ++counter) {
    Serial.println(cuenta);
    cuenta += 1;
    delay(200); // Espera de 200 millisecond(s)
  }
  Serial.println("Termine de contar, empezare de nuevo");
  delay(300); // Espera de 300 millisecond(s)
}
```

#### Resultado

![](conteo-serie.gif)


## Recepción de datos por el puerto serial

Por medio del puerto serie, tambien podemos leer los datos recibidos y ejecutar alguna acción dependiendo del valor recibido.

### Ejemplo

En el siguiente ejemplo vamos leer un caracter recibido por el puerto serial, y encender el LED integrado en caso se reciba la letra "e" , o apagar en caso se reciba la letra "a".

#### Conexion (circuito)

No es necesaria ningun circuito, unicamente tener el Arduino conectado a la computadora por el cable USB

#### Programa en Bloques

![](leer-puerto-serial.png)

#### Codigo

```cpp
int caracter = 0;

void setup()
{
  Serial.begin(9600);

  pinMode(13, OUTPUT);
}

void loop()
{
  if (Serial.available() >= 1) {
    caracter = Serial.read();
    if (caracter == 101) {
      digitalWrite(13, HIGH);
    }
    if (caracter == 97) {
      digitalWrite(13, LOW);
    }
    Serial.println(caracter);
  }
  delay(10); // Delay a little bit to improve simulation performance
}
```

### Reto No. 1

### Reto No. 2

### Reto No. 3

### Reto No. 4