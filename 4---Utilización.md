# **Indicaciones de utilización**
Normalmente el medidor muestra el voltaje de la batería con cada arranque mostrando durante un segundo "VCC = x.xxV". Si este cae por debajo de un límite, se muestra una advertencia y debemos reemplazarla o recargarla lo antes posible.  

Los condensadores deben descargarse antes de medir. De lo contrario, el medidor puede dañarse al presionar el botón de inicio por su descarga. 

Si intentamos medir componentes en circuito, el equipo debe estar desconectado de la fuente de alimentación y debemos asegurarnos que no hay voltaje residual en el equipo. 

Si queremos medir valores de resistencia muy pequeños, debemos tener en cuenta la resistencia de los conectores y cables. La calidad y el estado de los conectores es importante, y también la resistencia de los cables utilizados para la medición. Esto mismo es aplicable para la medición de resistencia equivalente de condensadores. Con un cable de conexión deficiente, un valor de ESR de 0.02Ω puede llegar a valer 0.61Ω.

El dispositivo es poco preciso cuando medimos inductancia y resistencia equivalente. 

# **Menú de opciones y medición de componentes**
Una vez dentro de alguna de las opciones una pulsación larga permite salir de esta opción. El menú dispone de las siguientes entradas:

• **Switch off**. Esta opción nos permite apagar el dispositivo.

• **Transistores**. Comprobación de transistores. Es también la opción por defecto cuando se enciende el medidor. 

**Transistores PNP y NPN**. Conectamos cada patilla en un TP del zócalo y tras la comprobación se muestra el símbolo de un transistor con los nombres de las patillas y un número asociado, el tipo y si es NPN o PNP, la ganancia en corriente hFE, la tensión base-emisor,  las corrientes y la relación entre el nombre de las patillas y el TP asociado, es decir que patilla es cada cual. 

En la imagen siguiente se muestran los datos correspondientes a la prueba del transistor 2N2222A:

![](https://github.com/fgcoca/Medidor-componentes-GM328A/blob/master/images/Transistor.png)

Cuando medimos transistores JFET y MOSFET no es posible definir el drenador debido a que la corriente por la puerta del transistor rs del mismo nivel que la del drenador. Esta corriente es a menudo más alta que la corriente, que se puede alcanzar con el circuito de medición del medidor. 

• **Frequency**. Medida de frecuencia. Para frecuencias inferiores a 25 kHz, la medición normal de frecuencia se da seguida de una medición del período de tiempo. Esta medición adicional solo se da después de una medición de frecuencia normal.

• **F-Generator**. Generación de señal cuadrada con varias frecuencias a elegir rotando el encoder. 

• **10-bit PWM**. PWM de 10 bits. Esta función genera una frecuencia fija de 7812.5 Hz con ancho de pulso seleccionable en el pin TP2. Inicialmente el ancho está en el 50%. Con una pulsación breve  (menos de medio segundo) el ancho de pulso aumenta en un 1%, con una pulsación más larga, el ancho de pulso aumenta en un 10%. Cuando superamos el 99% se comienza el ajuste desde 0%. Si la pulsación es superior a los 1.3 segundos salimos al menú. 

• **C+ESR@TP1:3**. Función de medición de capacidad con los pines TP1 y TP3. Hay que tener la precaución de descargar completamente los condensadores antes de medir y si se mide en línea el equipo donde medimos debe estar desconectado de la alimentación. Tenga en cuenta que la capacitancia que se debe medir debe descargarse completamente antes de la prueba, si se mide en línea, el circuito debe cortarse antes de la prueba. Se pueden medir capacidades desde 2μF hasta 50mF. Debido a que el voltaje de medición es de unos 300 mV, en la mayoría de los casos el condensador puede medirse “en circuito" sin desmontaje previo.

En la imagen vemos el resultado de la medida de un condensador electrolítico de 100 uF:

![](https://github.com/fgcoca/Medidor-componentes-GM328A/blob/master/images/C_electrolitico.jpg)

• **L-R serie**. Permite realizar medidas de resistencias en serie con inductancias en TP1 y TP3. En la imagen siguiente vemos el aspecto de esta entrada del menú.

![](https://github.com/fgcoca/Medidor-componentes-GM328A/blob/master/images/Menu_L-R.png)

• **1-| |-3**. Medida de capacidad de condensadores de muy baja capacidad. En la imagen vemos el resultado de la medida de un condensador de 100 nF. Observamos la gran tolerancia en estas capacidades tan bajas así cómo los datos de resistencia serie equivalente y tensión de fuga en porcentaje.

![](https://github.com/fgcoca/Medidor-componentes-GM328A/blob/master/images/C-lenteja.jpg)

• **C(uF) – correction**. Esta función establece el valor de corrección para la medición de condensadores grandes, los valores positivos reducirán los resultados de medición. En la imagen siguiente vemos el resultado de medir el mismo condensador electrólitico que antes pero con una corrección del -2%.

![](https://github.com/fgcoca/Medidor-componentes-GM328A/blob/master/images/C-electr-correc.jpg)

• **Selftest**. Con la función de menú "Selftest" se realiza una calibración completa del medidor. 

• **Voltage**. Medida de tensión continua con un valor máximo de 50V. 

• **Show data**. Muestra datos internos del medidor. 

# **Algunos ejemplos de medida**

En el video del enlace podemos ver el resultado de medir varios componentes partiendo del componente insertado en el zócalo.

[Enlace al video en Youtube](https://youtu.be/B4oZl78PpGw)