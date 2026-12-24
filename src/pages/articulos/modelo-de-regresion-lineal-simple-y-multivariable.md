---
layout: ../../layouts/PostLayout.astro
title: "Modelo de regresion lineal simple y multivariable"
description: "En esta hoja hablo sobre mi estudio en machine learning, especialmente en el modelo de regresion lineal"
date: "2026-12-09"
category: "IA"
---

Estoy comensando ha aprender algo de machine learnding con el fin de implementarlo en un proyecto que tengo mas adelante esta es la primera entrada o como lo llamo yo hoja de estudio, cree este blog con ayuda de IA de Gemini para ser exactos con el fin de registrar mi avance ademas de poder ayudar a alguien mas en mi mision de busqueda del conocimiento. 
el dia de 8 de diciembre del 2026 comence a estudiar sobre este tema y lo primero que vi fue la regreseion lineal simple que en pocas palabras es intentar predecir un resultado con respecto a unos datos previos. en esta hoja no hablare sobre la matematica  en si del modelo si no que solo en la programacion, ya que esta matematica la dejare para mas adelante  en otra hoja entonces comencemos con esto.\
\
Lo primero que vamos hacer para programar este sencillo modelo es es definir primero los conocimientos que necesitamos, debemos saber algo de python almenos la sintaxis basica con esto seria suficiente ya que realmente no es muy complejo, vamos a manejar varias librerias para poder hacer esto la primera sera [*Pandas*](https://pandas.pydata.org/) que es una libreria para el analisis de datos pero si no estan dentro de este mundo la IA, la IA no es que miles de calculos algebraicos y estadisticos, otra libreria que vamos a usar es [*Matplotlib*](https://matplotlib.org/) que es una libre para hacer graficos y tiene muy buena sinergia con pandas 

```python
import pandas as pd
import matplotlib.pyplot as plt
```
con el codigo anterior lo que haces es importar las librerias que usaremos. Los datos que usaremos en son de este [repocitorio](https://github.com/Adrian-Cancino/Machine-Learning-ScikitLearn/tree/main/Conjuntos%20de%20datos) y usamos la base de datos Advertising.csv que estan en el repocitorio. ahora lo que vamos hacer es cargar los datos que usaremos 

```python
data = pd.read_csv('/content/sample_data/Advertising.csv')
data.head()
```
usamos la funcion read_csv() que es parte de pandas y nos permite leer documentos .csv ya una ves declarada con esa funcion usamos .head() que nos permite tener la informacion en general de los datos que nos permite dar una vision de que datos estamos hablando. asi se ve al ejecutar
![head de los datos](../../assets/images/284613bf239446bf858a0ea06500a192.webp)

luego de estos vamos a limpiar un poco los datos en este caso tenemos una columna 0 que no nos da nada de informacion para eliminar la columna vamos a usar lo siguiente 

```python
data = data.iloc[:,1:]
```
con esto lo que hicimos es eliminar todas las colunas que estan antes de de la columna 1 *recordemos que la primera colma es 0 y la segunda es 1* 

![datos limpios del ejercicio](../../assets/images/6f370c0b1c9a4471bd2e0a4f093159c6.webp)

Luego vamos a usar 3 funciones de pandas muy utililes para entender un poco mas la informacion
```python
data.info()#permite mostrar informacion en general de los datos 
data.describe()# es una funcion que nos calcula directamente algunas variables estadisticas para entender mejor los datos 
data.columns # nos muestra cuantas columnas y el nombre de cada una de ellas
```
Ya sabiendo que columnas ahi en nuestros datos vamos graficarlos para poder entender mejor, pero antes vamos a resumir de que hablan estos datos, lo primero es que tenemos 4 columnas 3 de ellas son TV Radio y Newspaper esas son variables que indican el valor que se ha invertido en publicidad en esa misma plataforma y por ultimo Sales que es el valor que se a retornado con esas inversiones para entender un poco mejor vamos a graficar cada una de las variablkes con respecto a Sales que es la variable que depende para ellos mavos a usar matplotlib.

```python
cols = ['TV', 'Radio', 'Newspaper']
for col in cols:
  plt.plot(data[col], data['Sales'], 'ro')
  plt.title('ventas respecto a la publicidad en %s' % col)
  plt.xlabel(col)
  plt.ylabel('Sales')
  plt.show()
```
Esto es un bluque for que nos permite recorrer cada uno de los valores del array cols y por cada recorrigo graficar con puntos los valores de la variable 

![Grafico de las variables](../../assets/images/9a145af40c594a4da152007f119dfaed.webp)
se podria hacer un pequeño analisis solo viendo esto, podemos decir que puede que exista alguna relacion entre la variable Sales y TV porque si notamos cuando una crece la otra tambien lo hace por parte del Radio pasa algo muy similar pero no es tan marcado como en TV y en el Newspaper pordemos asegurar que no ahi casi correlacion, porque hacemos este analisis? lo hacemos mas que todo porque vamos a trabajar con un modelo de [regresion lineal](https://es.wikipedia.org/wiki/Regresi%C3%B3n_lineal) puedes consultar un poco mas de informacion en ese enlace, pero en pocas palabras el modelo hara estimacion con respecto a larelacion entre las variables previas si en las variables anteriones por ejemplo en newspaper vemos que no ahi una relacion clara y por ello lo mas probable es que nuestro modelo no funcione muy bien esto lo evidenciaremos mas adelante con el modelo.
\
Ahora para poder entrenar nuestro modelo vamos a usar una libreria que se llama [scikit-learn](https://scikit-learn.org/stable/) que es la libreria por exelencia de la IA en python, para trabajar con esto vamos a importar algunos de sus paquete el primero sera el modelo de regresion lineal, luego un modelo de selecion para que nos permita entrenar nuestro modelo y por ultimo unos indicadores que nos permitiran medir la caldiad de nuestro modelo 
```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import r2_score, root_mean_squared_error
```
ahora les voy a presentar a nuestro pequeño modelo 

```python
def mode_predict(independiente):
  x = data[independiente].values.reshape(-1,1)
  y = data['Sales'].values

  x_train, x_test, y_train, y_test = train_test_split(x,y,test_size=0.2,random_state=42)
  model = LinearRegression()
  model.fit(x_train,y_train)
  y_predict = model.predict(x_test)

  rmse = root_mean_squared_error(y_test, y_predict)
  print("RMSE:", rmse)
  print('R2:', r2_score(y_test, y_predict))


  plt.plot(x_test,y_test,'ro')
  plt.plot(x_test,y_predict)
  plt.show()
```
ese es todo nuestro modelo vamos a explicar linea por linea. Primero que todo definimos una funcion para poder llamar nuesto modelo mas adelante en este caso lo llame *mode_predict* este modelo revcibe un parametro que sera nuesta variable independiente  puede ser TV Radio o newspaper, luego de esto cargamos nuestos datos. 

```python
 x = data[independiente].values.reshape(-1,1)
 y = data['Sales'].values
```
Miremos un poco a x, en el le estamos diciendo que nos pase la informacion de los que esta en la columna o la variable que allamos puesto al ejecutar la funcion, nos devolvera los valores pero como sklearn esta diseñada para recibir una matris y no un arreglo, lo que hacemos es usar el metodo *.reshape(-1,1)* que lo que hace es rediceñar en una matris ese arreglo.

Luego de eso pasamos a crear las variables de entreamiento y entrenar el modelo en si

```python
 x_train, x_test, y_train, y_test = train_test_split(x,y,test_size=0.2,random_state=42)
  model = LinearRegression()
  model.fit(x_train,y_train)
  y_predict = model.predict(x_test)
```
Aca es muy simple creamos dos variables una de entramiento y dos de testeo que nos ayudara a verificar el valor, en el entrenamiento del modelo no podemos gastar todos lo datos en entreenar el modelo por lo que definimos cuanto queremos gastar de los datos entrenando y cuantos para testeo en este caso para testeo usamos 20% de los datos y el 80% restante como datos de entrenamiento.

Luego por ultimo hacemos las mediociones de calidad, usaremos dos medidores el RMSE y el R2 no voy a explicar a fondo estos dos porque tengo pensado hacer una hoja especial para esto junto con el modelo matematico, pero lo importante es que entre mas grande sea RMSE el modelo es peor y entre mayor de R2 el modelo es mejor. o sea si RMSE es 5 y el R2 es 0.2 eso significa que el modelo esta mal porque R2 varia entre 0 y 1 si esta mas cerca de 1 es mejor, encuanto a RMSE es un poco mas complejopoque depende de dato menor, ese dato menor lo conseguimos haciendo nuestro escaneo con data.describe() que hicimos la principio 

![Grafico del modelo entrenado](../../assets/images/1d58a26530f545cd92855e7ee9126887.webp)

la idea de esto es que la linea azul toque la mayora de los puntos eso seria un analisis visual pero con nuestras mediciones por parte de RMSE y R2 podemos decir que el modelo que mejor se comporta es el de la TV, pero la idea principal de todo es ver con cual de las variables se puede predecir mejor, entonces aca entra otro modelo que es el modelo de regresion lineal multiple que solo lo pondre y en otra hoja lo explicare aparte 


```python
import seaborn as sns

x = data.drop(['Newspaper','Sales'],axis=1).values
y = data['Sales'].values

x_train, x_test, y_train, y_test = train_test_split(x,y,test_size=0.2,random_state=42)
model = LinearRegression()
model.fit(x_train,y_train)
y_predict = model.predict(x_test)

rmse = root_mean_squared_error(y_test, y_predict)
print("RMSE:", rmse)
print('R2:', r2_score(y_test, y_predict))


sns.regplot(x= y_test,y = y_predict)
```
aca usamos dos variables para entrenar el modelo lo que no permite tener un modelo mucho mejor en la predicion de los datos 
![modelo de regrecion lineal](../../assets/images/694ad4c93f564447be070b7091727049.webp)

\
Esto es todo por ahora mas adelante montare la explicacion de este otro modelo para que lo tengamos claro.
hasta luego...
