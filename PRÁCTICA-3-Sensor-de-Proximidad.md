# DESCRIPCIÓN
Se implementara un sistema basado en microcontrolador y desarrollado con el compilador XC8. También se usara un sensor  de  proximidad  midiendo  el  ancho  de  pulso  de  su  señal  de salida mostrando el resultado en un arreglo de displays de 7 segmentos.
# OBJETIVO
Hacer  uso  de  puertos,  interrupciones  y  timers  para  el  desarrollo  de  aplicaciones  de  mayor  complejidad donde los tiempos de respuesta son cruciales.
# MATERIALES
* Protoboard
![](https://github.com/andreamgr/Practica3_LabMicro/blob/Alan/Saved%20Pictures/protoboard.jpg)
* PIC18F4550
![](https://github.com/andreamgr/Practica3_LabMicro/blob/Alan/Saved%20Pictures/PIC18.jpg)
* Sensor de proximidad ultras ́onico HC-SR04
https://github.com/andreamgr/Practica3_LabMicro/blob/Alan/Saved%20Pictures/sensor.jpg
* LCD 16x4
https://github.com/andreamgr/Practica3_LabMicro/blob/Alan/Saved%20Pictures/lcd.jpg
![](IMAGENES)
# DESARROLLO
1. Se buscaron y actualizaron las librerías de la pantalla LCD
2. Se realizó el código utilizando Timer 0, con su interrupción, pues esta daba un resultado más exacto:
![/timer0.jpg](IMAGENES)
Si el sensor ultrasónico manda un puslo Echo, cada 29.2 uS, mediante la interrupción, la distancia se incrementará 0.5 cm, y al salir de este pulso, la 
interrupción se limpia; tanto en el tiempo, como en la precarga (TMR0) y distancia.
![/medicion.jpg](IMAGENES)
3.Finalmente se implementó la simulación en proteus para después pasar al modelo físico. 
![/proteus.jpg](IMAGENES)

# PREGUNTAS Y RESULTADOS
1.  ¿Cómo implementaste la detección del pulso generado por el sensor y como lo mediste?
2.  Menciona algún otro problema presentado y la forma de solucionarlo.
# VIDEO DEL PROTOTIPO
En el siguiente video se muestra la demostración de forma física: 
**https://youtu.be/WVfyYP5_ARQ**

