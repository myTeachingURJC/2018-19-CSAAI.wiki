# CSS

## Diseño de la página (layout)

(TODO)
* [Float](https://www.w3schools.com/css/css_float.asp)
* [Layout](https://www.w3schools.com/css/css_website_layout.asp)

```css
/* Create three equal columns that floats next to each other */
.column {
  float: left;
  width: 33.33%;
  padding: 15px;
  box-sizing: border-box;
}

/* Clear floats after the columns */
.row:after {
  content: "";
  display: table;
  clear: both;
}
```

* ¿¿¿¿Práctica 5???

webRTC: http://www.arianamillan.com/tutoriales/webrtcbeneficios.php
https://webrtc.github.io/samples/

## Web de josemaria

[https://gsyc.urjc.es/jmplaza/csaai/](https://gsyc.urjc.es/jmplaza/csaai/)

## Manipulación de vídeo

http://html5doctor.com/video-canvas-magic/  
https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Manipulating_video_using_canvas  

## WebRTC

https://www.safaribooksonline.com/library/view/real-time-communication-with/9781449371869/ch01.html
https://en.wikipedia.org/wiki/WebRTC

API para permitir que navegadores y aplicaciones puedan intercambiar información multimedia en tiempo real. El objetivo es que se puedan establecer enlaces peer-to-peer desde los navegadores, sin usar plugins: Chats, vídeoconferencias, etc.

Proyecto open-source

### API javascript

Ofrece los siguientes servicios:
* Acceso a dispositivos multimedia de la máquina (cámaras, micrófonos...)
* Conexion Peer-peer para multimedia
* Conexion de datos (peeer-peer) para intercambio de datos entre las dos partes. Se basa en websockets
* Obtener estadístincas de las sesiones 

https://developer.mozilla.org/es/docs/Web/API/WebRTC_API




# Arquitecturas de red para multimedia

* WebRTC (RTP). Interactivas
* MPEG-DASH (HTTP). Streaming
  * https://bitmovin.com/status-mpeg-dash-today-youtube-netflix-use-html5-beyond/
  * https://en.wikipedia.org/wiki/Dynamic_Adaptive_Streaming_over_HTTP

https://www.youtube.com/watch?v=2Z2PDsqgJP8

## RTP
* https://es.wikipedia.org/wiki/Protocolo_de_transporte_en_tiempo_real
* 

## General

* Contenido multimedia: Media(plano usuario) + señalización (control)


## Mpeg-dash

* De: https://www.encoding.com/mpeg-dash/
* DASH: Dynamic Adaptive Streaming over HTTP.  Objetivo: simplificar y unificar. Al ser http, puerto 80, puede llegar a todos los sitios
* Es un estándar abierto
* Arquitectura: Servidor multimedia. Al que se conectan clientes DASH
* En el servidor hay dos tipos de contenido:
  * MPD (Media presentation description): índice de contenidos disponibles, sus URLs
  * Segmentos: Los bitstreams multimedia

Vídeo UPV: https://www.youtube.com/watch?v=d3vN7zkNGBY
https://riunet.upv.es/handle/10251/83220





