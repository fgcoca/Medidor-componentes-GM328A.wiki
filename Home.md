# **Instrucciones del medidor de componentes**

***

El GM328 es un medidor de:
* Transistores
* ESR (del ingles, Equivalent Serial Resistor)
* LCR (inductancia, capacidad y resistencia)
* Frecuencímetro o contador de frecuencia (Cymometer)
* Voltimetro DC hasta 50V
* Generador de onda cuadrada. 

El aspecto del medidor lo vemos en la imagen siguiente:
![Aspecto](https://github.com/fgcoca/Medidor-componentes-GM328A/blob/master/images/comprobador.png)

# **Especificaciones**
- Voltaje de entrada: de 6.8V a 12V DC
- Consumo de corriente de funcionamiento: aproximadamente 30 mA
- Detecta automáticamente transistores bipolares NPN, PNP, MOSFET, JFET, diodos, DIAC, tiristores y TRIAC de pequeña potencia. 
- Identifica las patillas de los componentes
- En transistores bipolares mide la ganancia en corriente y el umbral de tensión base-emisor.
- En transistores MOSFET mide el umbral de tensión de puerta y la capacitancia de puerta.
- Mide resistencia y se muestra el símbolo de resistencia, con una resolución de 0.1 ohmios puede medir hasta 50M ohmios.
- Medida de capacidad de condensadores. El símbolo del condensador se muestra en la pantalla. Puede medir valores entre 30pF y 100mF con una resolución de 1pF.
- Medida de la tensión directa de diodos y mostrar los pines y el símbolo de diodo.
- Puede detectar diodos LED y medir la tensión directa.
- Identificación de diodos zener con tensión de ruptura inversa inferior a 4.5V. 
- Identificación con una medida las conexiones del puente rectificador.
- Medida de frecuencias entre 1Hz y 2MHz. 
- Medida de tensiones continuas por debajo de 50V.
- Entrega una señal cuadrada con frecuencia entre 1Hz y 2MHz.

A continuación vemos una imagen del medidor con la descripción de sus principales partes:
![Partes](https://github.com/fgcoca/Medidor-componentes-GM328A/blob/master/images/partes-comprobador.png)

# **Control del medidor de componentes**
El control del medidor se realiza mediante un encoder rotatorio con interruptor. Dispone de cuatro tipos de operación:
1. Pulsación corta. Enciende el medidor si está correctamente alimentado. Accedemos a la opción destacada del menú.
2. Pulsación larga. Accede al menú de funciones si no se detecta ningún dispositivo a probar. Este mismo comportamiento se consigue rotando en cualquiera de los sentidos el encoder. Permite salir de la función actual.
3. Rotar a izquierdas. Permite seleccionar los distintos elementos del menú.
4. Rotar a derechas. Permite seleccionar los distintos elementos del menú.

# **Comprobación de dispositivos**
El zócalo ZIF está dividido en tres puntos de prueba que denominaremos TP1, TP2 y TP3. La distribución de estos tres puntos de prueba es la siguiente:
![ZIF](https://github.com/fgcoca/Medidor-componentes-GM328A/blob/master/images/zocalo-TP.png)

El dispositivo a comprobar se fija o en los puntos de prueba SMT o en el zócalo ZIF (del inglés, Zero Insertion Force) accionando la palanca de la que va provisto. La palanca levantada 90º abre los orificios de prueba para introducir los pines del componente y cuando la pasamos a posición horizontal este queda fijado y listo para las pruebas. 

El dispositivo dispone de tres puntos de prueba digitales representados por TP1, TP2 y TP3 (del inglés Test Point). La posición de los pines del componente a probar sobre los TP es aleatorio ya que serán identificados y mostrados en pantalla tras la prueba.

Hay que tener especial cuidado con la prueba de condensadores ya que si estos están cargados electricamente pueden ocasionar daños en el medidor. __**ANTES DE PROBAR CONDENSADORES HAY QUE DESCARGARLOS.**__

# **Autocomprobación y Calibración**
La calibración del medidor eliminará errores y hará que el resultado final de la prueba sea más preciso. Existen dos tipos de calibración:
- Calibración rápida
- Calibración completa. Este método es el que debemos usar para la primera calibración.

## **Autocomprobación**
La autocomprobación se puede preparar conectando los tres puntos de prueba y presionando el pulsador. Aparecerá el texto “Selftest mode..?” y si no se hace nada se iniciará la comprobación y nos mostrará el valor de la resistencia de cortocircuito y tras unos instantes el medidor se apagará. 

Si el medidor no está calibrado el sistema nos enviará al proceso de calibración completa.
Utilizamos siempre el método de calibración de función completa para la calibración por primera vez. 
En el enlace tenemos un vídeo en el que se observa este proceso.
[Enlace al video de Youtube](https://youtu.be/grnAo5g5AXw)
