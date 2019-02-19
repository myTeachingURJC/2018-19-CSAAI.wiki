![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S04-Javascript/Portada/Portada.png)

# Sesión 5: Javascript II

* **Tiempo**: 50min + 50min
* **Objetivos**: Seguimos aprendiendo conceptos básicos de Javascript, que nos permitan hacer las prácticas

## Contenido

* [Contando clicks](#contando-clicks)
* [Creando objetos](#creando-objetos)
  * [Añadiendo un botón de decremento](#a%C3%B1adiendo-un-bot%C3%B3n-de-decremento)
  * [Constructores](#constructores)
* [Cronometrando con SetInterval](#cronometrando-con-setinterval)
  * [Ejemplo: Cronómetro](#ejemplo-cron%C3%B3metro)
* [Arrays](#arrays)
* [Calculadora](#calculadora)
* [El rincón friki](#el-rinc%C3%B3n-friki)
* [Descargas](#descargas)
* [Autor](#autor)
* [Créditos](#creditos)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Contando clicks

Vamos a hacer un programa en javascript que lleve la **cuenta** de las veces que hacemos **click** sobre un **botón**. En el fichero **HTML** tenemos un párrafo que hace las veces de display, y un botón para incrementar el contador

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Contador 01</title>
    <!-- Código javascript -->
    <script src="counter-01.js"></script>
  </head>

  <!-- Punto de entrada a nuestro código: en cuanto se haya
       cargado la página se llama a main() -->
  <body onload="main()">
    <p id="display">0</p>
    <button type="button" id="boton">INC</button>
  </body>
</html>
```

En el fichero **javascript** metemos nuestro programa dentro de la función **main()**, que ya sabemos que invocará una vez que esté la **página cargada** y todos los elementos **inicializados**

```javascript
function main()
{

  //-- Elementos de la interfaz gráfica
  display = document.getElementById('display')
  boton = document.getElementById('boton')

  //-- Contador
  var counter = 0;

  //-- Acciones
  boton.onclick = () => {
    //-- Incrementar el contador
    counter += 1

    //-- Mostrar contador en el display
    display.innerHTML = counter
  }
}
```

Primero obtenemos todos los elementos de la **interfaz gráfica** que necesitamos: el **display** y el **pulsador**. Luego definimos una **variable contador**, inicializada a **0**. Finalmente modificamos la **función de retrollamada** del botón para que cada vez que se apriete se **incremente el contador** y se introduzca su valor en el display

Lo **lanzamos** en el navegador, y tras darle cuatro veces al pulsador tendríamos lo siguiente:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-01.png)

Y en esta **animación** lo vemos en **acción**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-02.gif)

## Creando objetos

Los **objetos** en javascript son **contenedores** que almacenan pares **nombre:valor**.  Se puede tratar bien de **datos**, denominados **atributos**, o bien de **acciones** (funciones) que se denominan **métodos**

Partimos del ejemplo anterior del **contador** y lo rehacemos de la siguiente manera. Por un lado, **agrupamos** los dos elementos de la **interfaz** en el objeto **gui**. A través de gui tenemos acceso a todo lo relacionado con la interfaz gráfica, en vez que tenerlo disperson en elmentos aislados. Esto es muy cómodo por el objeto gui lo podemos pasar como parámetro a otras funciones

Por otro lado, el elemento **contador** lo convertimos en un **objeto** que contiene por un lado su **valor** y por otro el método **inc** para incrementarlo

El **fichero HTML** sigue siendo el mismo que antes:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Contador 02</title>
    <!-- Código javascript -->
    <script src="counter-02.js"></script>
  </head>

  <!-- Punto de entrada a nuestro código: en cuanto se haya
       cargado la página se llama a main() -->
  <body onload="main()">
    <p id="display">0</p>
    <button type="button" id="boton">INC</button>
  </body>
</html>
```

El nuevo **javascript** es el siguiente:

```javascript
function main()
{

  //-- Crear objeto gui, con los elementos de la interfaz gráfica
  //-- Al tenerlo agrupado podemos pasarlo como parámetro o asignarselo
  //-- a otro objeto
  var gui = {
    display: document.getElementById('display'),
    boton: document.getElementById('boton')
  }

  //-- Objeto contador: contiene el valor y el método para incrementarse
  var counter = {
    valor : 0,
    inc : function (value) {
      this.valor += value;
      gui.display.innerHTML = this.valor;
    }
  };

  //-- Acciones
  gui.boton.onclick = () => {
    counter.inc(1)
  }
}
```

La **función de retrollamada** del botón ahora sólo tiene que llamar al método **counter.inc(1)** para incrementarlo. Hemos añadido el parámetro para poder hacer, en el siguiente ejemplo, que también se decremente, sin más que cambiar el parámetro por -1. El funcionamiento es exactamente igual que el del ejemplo anterior

Las **funciones en javascript** se tratan como cualquier otro **objeto**, y por tanto se pueden usar para meter dentro de otros objeto, en un array, pasarlo como parámetro a otra función, etc...

#### Añadiendo un botón de decremento
Ahora queremos añadir un nuevo botón para decrementar el contador cada vez que se pulse. Por un lado modificamos el HTML para añadir el nuevo elemento:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Contador 03</title>
    <!-- Código javascript -->
    <script src="counter-03.js"></script>
  </head>

  <!-- Punto de entrada a nuestro código: en cuanto se haya
       cargado la página se llama a main() -->
  <body onload="main()">
    <p id="display">0</p>
    <button type="button" id="boton_inc">INC</button>
    <button type="button" id="boton_dec">DEC</button>
  </body>
</html>
```

En el **código javascript** añadimos el nuevo elemento dentro del objeto **gui** y establecemos una **nueva función de retrollamada** que invocará a **counter.inc(-1)**. El **objeto contador queda exactamente igual**: lo hemos podido reutilizar

```javascript
function main()
{

  //-- Crear objeto gui, con los elementos de la interfaz gráfica
  //-- Al tenerlo agrupado podemos pasarlo como parámetro o asignarselo
  //-- a otro objeto
  var gui = {
    display: document.getElementById('display'),
    boton_inc: document.getElementById('boton_inc'),
    boton_dec: document.getElementById('boton_dec')
  }

  //-- Objeto contador: contiene el valor y el método para incrementarse
  var counter = {
    valor : 0,
    inc : function (value) {
      this.valor += value;
      gui.display.innerHTML = this.valor;
    }
  };

  //-- Acciones: Incrmentar contador
  gui.boton_inc.onclick = () => {
    counter.inc(1)
  }

  //-- Decrementar contador
  gui.boton_dec.onclick = () => {
    counter.inc(-1)
  }

}
```

En la interfaz aparecen ahora los **dos botones**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-03.png)

Y el nuevo **funcionamiento** se muestra en esta **animación**: incrementamos y decrementamos el contador

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-4.gif)

### Constructores

El **objeto contador** lo hemos declarado como un **objeto literal**: sólo hay uno. Se suele hacer así cuando hay que estructurar un elemento que es único. Sin embargo, lo normal es tener que crear **varios objetos**. Modificaremos el ejemplo anterior para tener **2 contadores**, cada uno controlador por sus 2 teclas de incremento y decremento. Los constructores se definen como **funciones**, y se crean usando var y la palabra reservada new

El fichero **HTML** es:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Contador 04</title>
    <!-- Código javascript -->
    <script src="counter-04.js"></script>
  </head>

  <!-- Punto de entrada a nuestro código: en cuanto se haya
       cargado la página se llama a main() -->
  <body onload="main()">
    <p id="display1">0</p>
    <button type="button" id="boton_inc1">INC</button>
    <button type="button" id="boton_dec1">DEC</button>
    <br><br>
    <p id="display2">0</p>
    <button type="button" id="boton_inc2">INC</button>
    <button type="button" id="boton_dec2">DEC</button>

  </body>
</html>

```

Y el nuevo **javascript**. La **función counter** es el **constructor**. Devuelve un objeto contador. Como argumento se le pasa el **display** a usar para cada contador creado. Se almacena en el interior del objecto y se usa cada vez que se llama al **método inc** para modificar su valor

```javascript
function counter(display)
{
  this.valor = 0;

  //-- Almacenar el display donde mostrar el contador
  this.display = display;

  //-- Modificar contador (y mostrarlo)
  this.inc = function(value) {
    this.valor += value;
    this.display.innerHTML = this.valor
  }
}

function main()
{

  //-- Crear objeto gui, con los elementos de la interfaz gráfica
  //-- Al tenerlo agrupado podemos pasarlo como parámetro o asignarselo
  //-- a otro objeto
  var gui = {
    //-- For counter 1
    display1: document.getElementById('display1'),
    boton_inc1: document.getElementById('boton_inc1'),
    boton_dec1: document.getElementById('boton_dec1'),

    //-- For counter 2
    display2: document.getElementById('display2'),
    boton_inc2: document.getElementById('boton_inc2'),
    boton_dec2: document.getElementById('boton_dec2')

  }

  //-- Crear los dos objetos contadores
  var c1 = new counter(gui.display1)
  var c2 = new counter(gui.display2)

  //-- Acciones: Incrmentar contador 1
  gui.boton_inc1.onclick = () => {
    c1.inc(1)
  }

  //-- Decrementar contador 1
  gui.boton_dec1.onclick = () => {
    c1.inc(-1)
  }

  //-- Acciones: Incrmentar contador 2
  gui.boton_inc2.onclick = () => {
    c2.inc(1)
  }

  //-- Decrementar contador 2
  gui.boton_dec2.onclick = () => {
    c2.inc(-1)
  }
```
Esta es la pinta que tiene la **interfaz**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-05.png)

y en esta **animación** se muestra su **funcionamiento**

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-06.gif)

### Cronometrando con setinterval

En javascript podemos ejecutar **acciones temporizadas** por medio de la función **setinterval**, que llama a una función cada cierto tiempo

El siguiente programa se puede **probar directamente** en la **consola** de javascript del navegador. Primero definimos la funcion que queremos que se ejecute cada cierto tiempo. La podemos llamar como queramos:

```javascript
function timer() {
  console.log("Tic")
}
```

Simplemente haremos que salga un **mensaje** por la consola cada vez que se llama. Ahora la activamos con setInterval para que se ejecute cada segundo (1000 milisegundos)

```javascript
t1 = setInterval(timer, 1000)
```

Al hacerlo, veremos cómo la consola se actualiza **cada segundo**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/contador-07.gif)

Para **desactivarlo** hay que llamar a la funcion clearInterval y pasarle como argumento el valor de temporizador obtenido en su creación:

```javascript
clearInterval(t1)
```

#### Ejemplo: Cronómetro

Vamos a usar **setinterval** para crear un **cronómetro con dos botones**, uno para **arrancar** y otro para **parar**. Para ponerlo a cero hay que **recargar la página**. Empezamos por el **html**:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Cronometro 01</title>
    <!-- Código javascript -->
    <script src="crono-01.js"></script>
  </head>

  <!-- Punto de entrada a nuestro código: en cuanto se haya
       cargado la página se llama a main() -->
  <body onload="main()">
    <p id="display">0</p>
    <button type="button" id="start">Start</button>
    <button type="button" id="stop">Stop</button>

  </body>
</html>
```

Sólo definimos un párrafo que hace de **display**, y los **dos botones**, identificador como **start** y **stop**. El código **javascript** es el siguiente:

```javascript
function main()
{

  //-- Crear objeto gui, con los elementos de la interfaz gráfica
  //-- Al tenerlo agrupado podemos pasarlo como parámetro o asignarselo
  //-- a otro objeto
  var gui = {
    //-- For counter 1
    display: document.getElementById('display'),
    boton_start: document.getElementById('start'),
    boton_stop: document.getElementById('stop'),
  }

  var crono = {
    ms: 0,
    seg: 0,
    min: 0,
    timer: null,
    display: gui.display,
    inc : function() {
      this.ms += 10;
      if (this.ms >= 1000) {
        this.seg += 1;
        this.ms = this.ms - 1000;
      }

      if (this.seg >= 60 ) {
        this.min += min;
        this.seg = this.seg - 60;
      }

      //-- Show in the display
      time = this.min + ":" + this.seg + ":" + this.ms;
      this.display.innerHTML = time;
    }
  }

  //-- Acciones: Incrmentar contador 1
  gui.boton_start.onclick = () => {
    if (!crono.timer)
      crono.timer = setInterval(()=>{crono.inc()}, 10);
  }

  gui.boton_stop.onclick = () => {
    if (crono.timer) {
      clearInterval(crono.timer);
      crono.timer = null;
    }
  }
}

```

Creamos el objeto **gui** que contine a todos los elementos de la interfaz html: el display y los dos botones. Luego creamos el **objeto crono** que almacena las propiedades **ms**, **seg** y **min** con los milisegundos, segundos y minutos transcurridos. Este objeto también almacena el **identificador del temporizador** (timer) devuelto por setInterval. Esto nos permitirá **desactivarlo**

El objeto crono tiene un único **método**: **inc()**, que es el que se ejecuta cada **10 milisegundos**, y es el que recalcula el tiempo, además de actualizar el **display** con el nuevo valor

La función de **retrollamada** del **botón de start** se encarga de llamar a **setinterval**, pero sólo una vez. Se usa el atributo timer para saber si ya estaba en marcha o no. Con la función de retrollamada de stop se elimina el temporizador, si es que estaba lanzado

Este es un ejemplo de **funcionamiento**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S05-Javascript/crono-01.gif)

### Arrays

Los arrays nos permiten agrupar elementos heterogéneos, y enumerarlos. A diferencia de otros lenguajes, los elementos almacenados en un array pueden ser cualquier objeto javascript: una cadena, una función, un objecto...

Este es un ejemplo de **array de cadenas**:

```javascript
var identificador = ["display", "boton1", "boton2"];
```

Accedemos a los elementos usando su índice. El primer elemento es el 0. Así, el elemento identificador[0] representa a la cadena "display". El atributo **length** nos da su tamaño

Los arrays los podemos **recorrer** de diversas formas. Este ejemplo recorre los tres identificadores anteriores e imprime sus cadenas

```javascript
for (i=0; i<identificador.length; i++) {
  console.log(identificador[i])
}
```

Otras forma es con **forEach**. Es un método que invoca a la función de retrollamada para cada uno de los elementos

```javascript
function mi_funcion(value) 
{
  console.log(value);
}
identificador.forEach(mi_funcion);
```

Esto se puede poner de forma **más compacta** así:

```javascript
identificador.forEach((value) => {console.log(value)})
```

* **Más información** sobre los arrays en [El tutorial del W3School](https://www.w3schools.com/js/js_arrays.asp)

### Calculadora

* Guías dadas por el profesor para la resolución de la práctica de la calculadora
* Concepto de máquina de estados

# El rincón friki

* [Aframe](https://aframe.io/): Realidad virtual en el navegador, con javascript

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Creditos

* Creado a partir del contenido generado por el profesor [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)