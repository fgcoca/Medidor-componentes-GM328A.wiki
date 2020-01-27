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

