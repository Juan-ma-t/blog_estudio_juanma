<!-- ejercicio que me costo entender. 
    La carga que entra a la terminal positiva de un elemento es
    q 5 10 sen 4pt mC mientras que la tensión a través del elemento (de más a
    menos) es v= 10 sen 4pt V
    a) Halle la potencia suministrada al elemento en t 5 0.3 s.
    b) Calcule la  
 -->

Hoy vamos a comenzar desarrollando uno de los ejercicios que tuvimos pendientes de la entrada anterior, lo deje aparte porque me costo un poco mas que los anteriores entonces, como para explicarlo acá tengo que repasarlo me sirve para entenderlo mucho mejor.

El ejercicios es el siguiente
>> 1.13 La carga que entra a la terminal positiva de un elemento es
>> 	 $$ q = 10 sin(4\pi t)mC $$
>> 	 mientras que la tensión a través del elemento(de más a menos) es 
>> 	 $$v = 10 (sin4\pi t) V$$
>> 	 a) Halle la potencia suministrada al elemento en t = 0.3s
>> 	 b) Calcule la energía suministrada al elemento entre 0 y 0,6s 

Entonces vamos a comenzar primiero definiedo las dos ecuciones importantes 
$$
	I = \frac{dq}{dt}
$$
y
$$
	Q = \int_{t^0}^{t^1}{p}\,dt
$$
esas dos ecuaciones son las  que usaremos, la única nueva realmente y no es tanto es la segunda donde se define el flujo de carga en el periodo de un tiempo, $p$ es la potencia que pasa en ese periodo de tiempo. 

Bueno ya explicado lo anterior vamos a comenzar lo primero será es hallar la corriente que como lo hemos hablado es la derivada de la carga con respecto al tiempo
$$
	I = 10 \,sin(4\pi t)\,dt	=  10 \, cos(4\pi t)\,*4t 
	\\  \\
	I = 40cos(4\pi t)
$$
ya con esto pasamos a hallar la potencia 
$$

	p = VI
	\\
	p =  10 (sin4\pi t) * 40cos(4\pi t) = 400 sin(4 \pi t)*cos(4\pi t)

$$
con ese ultimo valor de $p$ ahí una entidad trigonométrica que nos puede ayudar a resolverlo mas fácil $sin(2\theta ) =2sin(\theta)cos(\theta)$ ya con esto podemos decir que 
$$
	p = 200sin(8\pi t)
$$
ahora si no sabes de donde salio el 200 te lo explico, $400$ y $200 *2$ es lo mismo, entonces la identidad que hablamos hace un momento era $2sin(\theta)$, lo que hacemos es convertir el 400 en 200*2 para que la identidad salga directa sobrando solo el 200 que es el que queda ahi, ahora para responder a la pregunta a:
$$

	p(0,3) = 200sin(8\pi 0,3) = 597.56\, mW

$$
Y ahora pasamos a la segunda pregunta la b:
