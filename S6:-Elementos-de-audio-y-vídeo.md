![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/portada/Portada.png)

# Sesión 6: Elementos de audio y vídeo

* **Tiempo**: 50min + 50min
* **Objetivos**: TODO

## Contenido

* [Introducción](#introducci%C3%B3n)
* [Elemento Canvas: Dibujando gráficos 2D](#elemento-canvas-dibujando-gr%C3%A1ficos-2d)
  * [Ejemplo 1: Creando el canvas](#ejemplo-1-creando-el-canvas)
  * [Ejemplo 2: Dibujando el trazo de un rectángulo](#ejemplo-2-dibujando-el-trazo-de-un-rect%C3%A1ngulo)
* TODO
* [Descargas](#descargas)
* [El rincón friki](#el-rinc%C3%B3n-friki)
* [Autor](#autor)
* [Créditos](#creditos)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

* Vídeo y audio en internet era complicado: problema de los **codecs**
* **1996**: Adobe Flash Player (Flash)
* Con Flash se podían hacer aplicaciones web con video y audio. Lenguaje interpretado. Action Script (AS)
* **2005**: Nace Youtube. Necesario plug-in de Flash
* Problemas de Flash: Privativo (no es un estándar abierto). Soporte pocas plataformas
* **2010**: Apple veta flash
* **2014**: Llega HTML5 con Vídeo y Audio
* **2015**: Firefox deja de soportar Flash
* **2018**: Flash ya es el pasado. ¡No usar!

## Elemento canvas: Dibujando gráficos 2D

El elemento **CANVAS** nos permite definir regiones en nuestro documento HTML en las que podemos hacer **dibujos 2D** en tiempo real, utilizando **javascript**. Es un **lienzo en blanco**, donde pintar cualquier cosa

### Ejemplo 1: Creando el canvas

Comenzaremos creando un **canvas vacío**. Como siempre, lo definimos en el documento HTML, dándole un identificador (display en nuestro ejemplo). En el **documento HTML** situamos el elemento y su identificador, pero **NO** establecemos su tamaño ni su estilo. El canvas se define mediante la **etiqueta \<canvas\>**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Canvas 01</title>
    <link rel="stylesheet" href="canvas-01.css">
    <script src="canvas-01.js"> </script>
  </head>
  <body onload="main()">
    <h2>Canvas</h2>
    <canvas id="display"></canvas>
  </body>
</html>
``` 

En el fichero **canvas-01.css** definimos su **estilo**: lo bordeamos con una línea negra y establecemos el color de su fondo a azul, para distinguirlo

```css
/* Estilo del canvas:
   Lo bordeamos con una linea negra, y le damos
   fondo azul para distinguirlo
*/
canvas {
  background-color: lightblue;
  border-style: solid;
  border-width: 1px;
  border-color: black;
}
```
En el **código javascript** obtenemos el elemento canvas y fijamos sus **dimensiones** a **200x100**

```js
function main()
{
  //-- Obtener el elemento canvas
  var canvas = document.getElementById("display");

  //-- Definir el tamaño del canvas
  canvas.width = 200;
  canvas.height = 100;
}
```
Esto es lo que nos aparece al abrirlo en el **navegador**:

![](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/canvas-01.png)

### Ejemplo 2: Dibujando el trazo de un rectángulo

(TODO)

## Elemento Vídeo

### Atributos
(TODO)

### Etiquetas
(TODO)

### API javascript
(TODO)

## Elemento Audio

(TODO)

## Youtube

(TODO)

## Descargas

* [Dispositivas: Introducción al elemento HTML Vídeo](https://github.com/myTeachingURJC/2018-19-CSAAI/raw/master/wiki/S06-Audio-video/slides/T10-API_video.pdf)
* [Tutorial del canvas en el W3Shool](https://www.w3schools.com/html/html5_canvas.asp)

# El rincón friki

* (TODO)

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