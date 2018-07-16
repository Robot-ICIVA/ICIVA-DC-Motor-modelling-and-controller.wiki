# Contenido:

* [Diagrama del modelado del motor DC](#diagrama-del-modelado-del-motor-dc)
* [Parámetros del motor DC](#parámetros-del-motor-dc)
* [Procedimientos para encontrar dichos parámetros](#procedimientos-para-encontrar-dichos-parámetros)
* [Parámetros encontrados](#parámetros-encontrados)
* [Modelado en ecuaciones del motor DC](#modelado-en-ecuaciones-del-motor-dc)
* [Modelado del motor DC simulado en Matlab](#modelado-del-motor-dc-simulado-en-matlab)
* [Simulink y script en Matlab](#simulink-y-script-en-matlab)

# Diagrama del modelado del motor DC

![Diagrama_modelado](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado%20Motor%20DC/Diagrama_modelado.png)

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

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado%20Motor%20DC/Resistenca%20interna%20de%20los%20motores.png)


### Constante de tiempo e inductancia del motor 

Para encontrar el tau del motor se realizaron varias mediciones de corriente sobre diversas resistencias de entrada del orden 30-60 Ohmnios. Se observa la corriente que pasa por la resistencia de entrada y el voltaje maximo que cae sobre esta, con este valor se obtiene el voltaje de Tao conociendo que este voltaje es el 63.2% del voltaje maximo. 
En el osciloscopio se puede observar el Tau y asi finalmente podemos determinar la inductancia del motor.

* Ecuaciones:

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado%20Motor%20DC/EcuacionesTau.png)
 
En el osciloscopio se puede observar el tau:

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado%20Motor%20DC/Osci_medida_1.jpg)

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado%20Motor%20DC/Osci_medida_2.jpg)

### Inercia 

### Fricción

## Parámetros encontrados

* Resistencia del motor:

Motor izquierdo:

R = 1.1 Ohmnios

Motor derecho:

R = 1.1 Ohmnios

* Constante de tiempo:

Motor izquierdo:

Tau =  

Motor derecho:

Tau =

* Inductancia del motor:

Motor izquierdo:

L =

Motor derecho:

L =

* Inercia:

Motor izquierdo:

In =

Motor derecho:

In =

* Fricción:

Motor izquierdo:

B =

Motor derecho:

B =

## Modelado en ecuaciones del motor DC

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado%20Motor%20DC/EcuacionesModelado.png)

## Modelado del motor DC simulado en Matlab

![](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/blob/master/Imagenes_Proyecto/Modelado%20Motor%20DC/Modelado_matlab.png)

Salida del scope de ambos motores

## Simulink y script en Matlab

[Codigos](https://github.com/Robot-ICIVA/ICIVA-DC-Motor-modelling-and-controller/tree/master/Matlab/Modelado%20del%20Motor%20DC)

Regresar a [Contenido](#contenido)