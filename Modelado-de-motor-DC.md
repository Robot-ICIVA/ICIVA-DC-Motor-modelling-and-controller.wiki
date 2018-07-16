# Contenido:

* [Diagrama del modelado del motor DC](#diagrama-del-modelado-del-motor-dc)
* [Parámetros del motor DC](#parámetros-del-motor-dc)
* [Procedimientos para encontrar dichos parámetros](#procedimientos-para-encontrar-dichos-parámetros)
* [Parámetros encontrados](#parámetros-encontrados)
* [Modelado en ecuaciones del motor DC](#modelado-en-ecuaciones-del-motor-dc)
* [Modelado del motor DC simulado en Matlab](#modelado-del-motor-dc-simulado-en-matlab)
* [Simulink y script en Matlab](#simulink-y-script-en-matlab)

# Diagrama del modelado del motor DC

![Diagrama_modelado](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Diagrama_modelado.png)

## Parámetros del motor DC

Los parametros del modelado del sistema con motor DC son:

* Resistencia del motor "R"
* Constante de tiempo "Tau"
* Inductancia del motor "L"
* Inercia "In"
* Fricción "B"

## Procedimientos para encontrar dichos parámetros

* [Resistencia del motor](#resistencia-del-motor)
* [Constante de tiempo e inductancia del motor](#constante-de-tiempo-e-inductancia-del-motor)
* [Inercia](#inercia)
* [Fricción](#fricción)

### Resistencia del motor

Para poder determinar la resistencia del motor se realizaron varias medidas de corriente variando el voltaje de entrada y deteniendo el giro del motor, para asi no tener fuerza electro motriz (fem) y de esta forma tener Voltaje de inductancia despreciable. Finalmente se calculo la resistencia interna del motor con la ley de ohm.

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Resistenca%20interna%20de%20los%20motores.png)


### Constante de tiempo e inductancia del motor 

Para encontrar el tau del motor se realizaron varias mediciones de corriente sobre diversas resistencias de entrada del orden 30-60 Ohmnios. Se observa la corriente que pasa por la resistencia de entrada y el voltaje maximo que cae sobre esta, con este valor se obtiene el voltaje de Tao conociendo que este voltaje es el 63.2% del voltaje maximo. 
En el osciloscopio se puede observar el Tau y asi finalmente podemos determinar la inductancia del motor.

* Ecuaciones:

Ecuaciones del modelado:

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Ecuaciones%20del%20modelado%20del%20motor%20DC.PNG)
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/EcuacionesModelado.png)

Ecuaciones del Tau:

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/EcuacionesTau.png)

En el osciloscopio se puede observar el tau:

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Osci_medida_1.jpg)

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Osci_medida_2.jpg)

Ecuaciones para la inercia:

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Ecuaciones%20inercia.PNG)

## Parámetros encontrados

* Motor Derecho:
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Tabla%20rueda%20derecha.PNG)

Gráfica para calcular la resistencia de la rueda derecha:
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Grafico%20para%20el%20calculo%20de%20la%20resistencia%20derecha.PNG)

Gráfica de fricción de la rueda derecha:
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Grafica%20B%20derecha.PNG)

Grafica w obtenido vs w medido de la rueda derecha
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/w%20obtenido%20vs%20w%20medido%20derecho.PNG)

* Motor izquierdo:
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Tabla%20rueda%20izquierda.PNG)

Gráfica para calcular la resistencia de la rueda izquierda:
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Grafico%20para%20el%20calculo%20de%20la%20resistencia%20izquierda.PNG)

Gráfica de fricción de la rueda izquierda:
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Grafica%20B%20izquierda.PNG)

Gráfica w obtenido vs w medido de la rueda izquierda:
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/w%20obtenido%20vs%20w%20medido%20izquierdo.PNG)

## Modelado en ecuaciones del motor DC

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/EcuacionesModelado.png)

## Modelado del motor DC simulado en Matlab

![Modelado_matlab](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Modelado_matlab.png)

Salida del scope de ambos motores

Respuesta al sistema del motor derecho:
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Respuesta%20al%20sistema%20MotorDerecho.png)

Respuesta al sistema del motor izquierdo:
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Respuesta%20al%20sistema%20MotorIzquierdo.PNG)


## Simulink y script en Matlab
Funcion de transferencia:
![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado-Motor-DC/Funcion%20de%20trasnferencia%20simulink.PNG)

[Codigos](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/tree/master/Matlab/Modelado-del-Motor-DC)


Regresar a [Contenido](#contenido)