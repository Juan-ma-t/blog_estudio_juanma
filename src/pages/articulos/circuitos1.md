---
layout: ../../layouts/PostLayout.astro
title: "Análisis de Circuitos 1: Carga y Corriente"
description: Apuntes de Ingeniería Electromecánica basados en Sadiku, con fórmulas en LaTeX y ejemplos en Python.
date: "2026-12-19"
category: "Eléctrica"
---
<!-- entrada habla sobre lo que he estado estudiando en este caso sobre  -->

Hoy vamos ha hablar sobre lo que he estado haciendo, comence a estudiar anallisis de circutos porque es una de las materias mas importantes de mi carrera, estoy estudiando Ingenieria electromecanica y el analisis de circuitos es la base de dos de tres pilares importantes en mi carrera que son la electrica y la electronica, el estudio lo baso en el libro _Fundamentos de circuitos electricos 3 edicion de sadiku_, vamos a comenzar entonces

## Conocimientos previos 
antes de empezar ahi que aclarar que vamos ha tocar temas de fisica aplicada y vamos a necesitar un manejo optimo de derivadas e integrales ya que cuando veamos las definiciones se usaran.

---
Vamos a comenzar definicnedo dos conceptos myuy importantes _Carga_ y _Corriente_, estas dos son practicamente los ladrillos o las variables de cualquier circuto bueno hace falta una que es la _Tencion_ pero la _Carga_ y la _Corriente_ esta sumamente asociadas, vamos a definir la _carga_ como la cantidad de _electrones_ que ahi en un sitio, la definicion formal del libro para la carga 
>Carga es una propiedad eléctrica de las partículas atómicas de las que se compone la materia, medida en coulombs (C).

y la definicion para la corriente seria 
>Corriente eléctrica es la velocidad de cambio de la carga respecto al tiempo, medida en amperes (A).

Ahora como su defincion lo indica una carga se representa en coulombs, no voy a tocar el tema historico porque la verdad no lo he estuudia, esta unidad equivale a $1.6 \times 10^{-19}$
 electron eso queire decir que por cada electron ahi $1.6 \times 10^{-19}$, esto es muy importante porque la deficion de la corriente es la cvelocidad del cambio de la carga por esto podemos definiir matematicamente la relacion entre los dos 
 $$
I = \frac{dq}{dt} 
 $$

Esta formula es ladefinicion matematica de la corriente si recordamos la definicion tanto de la corriente como de una derivada notamos que es los mimos por asi decirlo, la derivada lo que mide es la relacion de cambio con respecta a una variable y la corrientes es esa relacion de cambio de la carga con respecto a tiempo. 

El libro nos pone varios ejercicion pero realmente solo voy a tocar dos un hallando la corriente con la carga y otro hallando la carga con la corriente, vamos a profundisar mas esto cuando lleguemos a definir el ejemplo completo al final de esta hoja

#### Primer ejemplo 
  _Calcule la cantidad de carga representado por dos millones de protones._

  un tema que no conmente y es que los electrones y los protones tienen la misma magnitud lo unico que cambia es el signo ya que el proton es positivo y el electron negativo. 
  Entonces aca nos piden hallar la carga que genera los dos millones de protones, como sabemos que los protones tiene una magnicutu de $1.6 \times 10^{-19}$ entonces para resolver eso bastaria solo con multiplicar este valor por dos millones 
  $$
        (1,6\times 10^{-19})*2 \times 10^{6} = 
  $$
con el fin de implementar todos los concimientos vamos a resolver de ves en cuando en python los resultados, en este caso vamos hacer el calculo con python 

```python
def calculo_carga_electrones(electron= 0, proton=0):
    if electron > 0 or electron < 0: 
        return electron * (-1.6e-19)
    if proton > 0 or proton < 0: 
        return proton * (1.6e-19)
particula = float(input('particula: '))
print(calculo_carga_electrones(proton=particula))
```

con ese codigo lo que hacemos es crear un funcion que puede recibir el numero de electrones o protones y calcula la carga total, en este caso nos da el valor de 
$$
3.2 \times 10^{-13}\,\text{C}
$$

#### Segundo ejemplo
_La corriente que fluye a través de un elemento es_
$$
i = \begin{cases} 
2\text{ A}, & 0 < t < 1 \\ 
2t^2\text{ A}, & t > 1 
\end{cases}
$$

_Calcule la carga que entra al elemento de t = 0 a t = 2 s._

en este ejemplo nos piden que encontremos la carga total que fluye, esta carga total ya no es la razon de cambio si no que nos piden el area bajo la curba entonces lo que tenemos que hacer es integral, se puede ver de la siguiente manera en como la corriente es la derivada de la carga y eneste caso tenemos ya la corriente la operacion contraria seria integral la corriente para hallar la carga esto lo hacemos con el siguiente planteamiento
$$
Q=\int_{0}^{t}{i}\,dt
$$
entonces teniendo en cuenta esto definimos la integral teniendo en cuenta que ya nos dan las fronteras nos piden entre 0 y 2 como es una funcion por partes se de la siguiente manera 
$$
    Q(0,2)= \int_{0}^{1}{2}\,dt + \int_{1}^{2}{2t^2}\,dt
$$
entonces integramos la primera parte de la funcion 
$$
    2t\Bigg|_{0}^{1} = 2C
$$

igualo la segunda parte de la funcion 
$$
    \frac{2t^3}{3} \Bigg|_{1}^{2}=\frac{2*2^3}{3}-\frac{2 * 1^3}{3} = 4,66666C
$$

al sumar esos dos valores 
$$
4,6666C + 2C = 6\frac{2}{3}
$$

entonces  $6\frac{2}{3}$ es la respuesta a nuestro ejercicio 

por el momento vamos a dejarlo aca porque tengo que terminal de hacer otras cuestiones, entonces mañana termino de escribir una proxima entrada en donde se explicare un ejercicio que se me dificulto bastante
