---
layout: ../../layouts/PostLayout.astro
title: "Análisis de Circuitos 2: Potencia y Energía"
description: "Desarrollo paso a paso del ejercicio 1.13 de Sadiku sobre carga, corriente, potencia y energía."
date: "2026-12-24"
category: "Eléctrica"
---

<!-- ejercicio que me costo entender. 
    La carga que entra a la terminal positiva de un elemento es
    q = 10 sen(4πt) mC mientras que la tensión a través del elemento (de más a
    menos) es v = 10 sen(4πt) V
    a) Halle la potencia suministrada al elemento en t = 0.3 s.
    b) Calcule la energía suministrada al elemento entre 0 y 0.6 s.
 -->

Hoy vamos a comenzar desarrollando uno de los ejercicios que tuvimos pendientes de la entrada anterior, lo deje aparte porque me costo un poco mas que los anteriores entonces, como para explicarlo acá tengo que repasarlo me sirve para entenderlo mucho mejor.

El ejercicio es el siguiente:

> **1.13** La carga que entra a la terminal positiva de un elemento es
>
> $$
> q = 10\sin(4\pi t)\,\text{mC}
> $$
>
> mientras que la tensión a través del elemento (de más a menos) es
>
> $$
> v = 10\sin(4\pi t)\,\text{V}
> $$
>
> a) Halle la potencia suministrada al elemento en $t = 0.3\text{ s}$.  
> b) Calcule la energía suministrada al elemento entre $0$ y $0.6\text{ s}$.

Entonces vamos a comenzar primero definiendo las dos ecuaciones importantes:

$$
I = \frac{dq}{dt}
$$

y

$$
W = \int_{t_0}^{t_1} p\,dt
$$

Esas dos ecuaciones son las que usaremos; la única nueva realmente es la segunda, donde se define la energía ($W$) suministrada en un intervalo de tiempo, siendo $p$ la potencia que pasa en ese periodo de tiempo.

Bueno, ya explicado lo anterior vamos a comenzar. Lo primero será hallar la corriente que, como lo hemos hablado, es la derivada de la carga con respecto al tiempo:

$$
I = \frac{d}{dt}\bigl(10\sin(4\pi t)\bigr) = 10\cos(4\pi t) \cdot 4\pi
$$

$$
I = 40\pi\cos(4\pi t)\,\text{mA}
$$

Ya con esto pasamos a hallar la potencia:

$$
p = vI = 10\sin(4\pi t) \cdot 40\pi\cos(4\pi t) = 400\pi\sin(4\pi t)\cos(4\pi t)\,\text{mW}
$$

Con ese último valor de $p$ hay una identidad trigonométrica que nos puede ayudar a resolverlo más fácil: $\sin(2\theta) = 2\sin(\theta)\cos(\theta)$. Ya con esto podemos decir que:

$$
p = 200\pi\sin(8\pi t)\,\text{mW}
$$

Ahora, si no sabes de dónde salió el $200\pi$, te lo explico: $400\pi$ y $200\pi \cdot 2$ es lo mismo; entonces, como la identidad de la que hablamos hace un momento usa $2\sin(\theta)\cos(\theta)$, convertimos el $400\pi$ en $200\pi \cdot 2$ para que la identidad salga directa, sobrando solo el $200\pi$ que es el que queda ahí. Ahora, para responder a la pregunta a:

$$
p(0.3) = 200\pi\sin(8\pi \cdot 0.3) \approx 597.56\,\text{mW}
$$

Y ahora pasamos a la segunda pregunta, la b:

En este caso usaremos la otra fórmala que hablamos al principio
$$
W = \int_{t_0}^{t_1} p\,dt
$$
entonces como sabemos que la energía es la integral de la potencia, vemos lo siguiente 
$$
	W = \int_{0}^{0.6}{200\pi sin(8\pi t)}\,dt 
$$
Recuerda que las fronteras salen del ejercicio que nos piden, ya que nos estan pidiendo lam  energia suministra hasta el tiempo 0.6, entonces ya con esto planteado solo quedaria resolver la integral, en este caso usaremos el cambio de variable $u = 8\pi t$ y $du = 8\pi$ ya con esto planteado resolvemos
$$
	W = 200\pi \int{sin(u)}\,\frac{du}{8\pi}
$$
Depejamos el $8\pi$ sacándolo fuera de la integral junto con el $200\pi$, quedando de la siguiente manera 
$$
	W = \frac{200\pi}{8\pi} \int{sin(u)}\, du
$$
Ya con esto resolvemos la integral con el cambio de variable y lo evaluamos en el limite quedando de la siguente manera

$$
	W = \frac{200 \pi}{8\pi} (-cos(8\pi t)) \bigg|_{0}^{0.6}=(\frac{200 \pi}{8\pi} (-cos(8\pi 0.6)))-(\frac{200 \pi}{8\pi} (-cos(0)))
	
$$

ya con esto lo unico que tenemos que hacer es evaluar y nos da como resultado 
$$45,225 mJ$$
Ya con esto es el resultado.

Esto seria todo por hoy mañana hablaremos de las reducción de fuentes y la ley de ohm que son los temas que he estado estudiando
*(Pendiente por completar en la próxima actualización.)*
