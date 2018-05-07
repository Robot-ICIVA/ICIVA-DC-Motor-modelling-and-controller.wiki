# Contenido:

* [Diagrama del modelado del motor DC](#Diagrama-del-modelado-del-motor-DC)
* [Parametros del motor DC](#Parametros-del-motor-DC)
* [Procedimientos para encontrar dichos parámetros](#Procedimientos-para-encontrar-dichos-parámetros)
* [Resistencia del motor](#Resistencia-del-motor)
* [Constante de tiempo e inductancia del motor](#Constante-de-tiempo-e-inductancia-del-motor)
* [Inercia](#Inercia)
* [Fricción](#Fricción)
* [Parametros encontrados](#Parametros-encontrados)
* [Modelado en ecuaciones del motor DC](#Modelado-en-ecuaciones-del-motor-DC)
* [Modelado del motor DC](#Modelado-del-motor-DC)
* [Simulación del modelo en Matlab](#Simulación-del-modelo-en-Matlab)
* [Simulink y script en Matlab](#Simulink-y-script-en-Matlab)

# Diagrama del modelado del motor DC

FOTO

## Parametros del motor DC

Los parametros del modelado del sistema con motor DC son:

* Resistencia del motor "R"
* Constante de tiempo "Tau"
* Inductancia del motor "L"
* "Kv"
* "Ki"
* Inercia "In"
* Fricción "B"

## Procedimientos para encontrar dichos parámetros

### Resistencia del motor

Para poder determinar la resistencia del motor se realizaron varias medidas de corriente variando el voltaje de entrada y deteniendo el giro del motor, para asi no tener fuerza electro motriz (fem) y de esta forma tener Voltaje de inductancia despreciable. Finalmente se calculo la resistencia interna del motor con la ley de ohm.

Tabla de voltajes, corriente y resistencias.


### Constante de tiempo e inductancia del motor 

Para encontrar el tau del motor se realizaron varias mediciones de corriente sobre diversas resistencias de entrada del orden 30-60 Ohmnios. Se observa la corriente que pasa por la resistencia de entrada y el voltaje maximo que cae sobre esta, con este valor se obtiene el voltaje de Tao conociendo que este voltaje es el 63.2% del voltaje maximo. 
En el osciloscopio se puede observar el Tau y asi finalmente podemos determinar la inductancia del motor.

* Ecuaciones:

Foto de ecuaciones
 
En el osciloscopio se puede observar el tau:

FOTO DEL OSCILOSCOPIO

### Inercia 

### Fricción

## Parametros encontrados

## Modelado en ecuaciones del motor DC

## Modelado del motor DC

## Simulación del modelo en Matlab

## Simulink y script en Matlab

