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
![](https://github.com/andreamgr/Practica3_LabMicro/blob/Alan/Saved%20Pictures/sensor.jpg)
* LCD 16x4
![](https://github.com/andreamgr/Practica3_LabMicro/blob/Alan/Saved%20Pictures/lcd.jpg)
# DESARROLLO
1. Se buscaron y actualizaron las librerías de la pantalla LCD
2. Se realizó el código utilizando Timer 0, con su interrupción, pues esta daba un resultado más exacto:
![](https://github.com/andreamgr/Practica3_LabMicro/blob/Alan/Saved%20Pictures/timer0.jpg)
Si el sensor ultrasónico manda un puslo Echo, cada 29.2 uS, mediante la interrupción, la distancia se incrementará 0.5 cm, y al salir de este pulso, la 
interrupción se limpia; tanto en el tiempo, como en la precarga (TMR0) y distancia.
![](https://github.com/andreamgr/Practica3_LabMicro/blob/Alan/Saved%20Pictures/main.jpg)
2. Se configuró el Timer 0, con la siguiente configuración:
![](https://github.com/andreamgr/Practica3_LabMicro/blob/Alan/Saved%20Pictures/tm30.jpg)
3.Finalmente se implementó la simulación en proteus para después pasar al modelo físico. 
![](https://github.com/andreamgr/Practica3_LabMicro/blob/Alan/Saved%20Pictures/proteus.jpg)
# PREGUNTAS Y RESULTADOS
1.  ¿Cómo implementaste la detección del pulso generado por el sensor y como lo mediste?
El sensor ultrasónico manda un pulso Echo cada 29.2 uS, mediante la interrupción, la distancia se incrementará 0.5 cm, y al salir de este pulso, la interrupción se limpia, y así varias veces.
2.  Menciona algún otro problema presentado y la forma de solucionarlo.
Las librerías para el LCD fueron un reto ya que no las estábamos implementado correctamente, también tuvimos unos problemas con la demostración de la distancia en el LCD debido a los delays que estábamos usando, al final logramos resolver los problemas a base de prueba y error. 
# VIDEO DEL PROTOTIPO
En el siguiente video se muestra la demostración de forma física: 
**https://youtu.be/WVfyYP5_ARQ**

