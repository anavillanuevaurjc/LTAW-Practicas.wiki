# Documentación técnica
A continuación va a proceder a explicarse la creación de un chat. Los ficheros utilizados se encuentran en en el siguiente enlace:
[P3](https://github.com/anavillanuevaurjc/LTAW-Practicas/tree/main/P3)
Ficheros utilizados:
* node_modules -> En su interior se encuentran los módulos instalados.
* package-lock.json -> En su interior se encuentran las dependencias del programa.
* server.js -> Servidor web. 
* chat.js -> Programa del cliente-navegador.
* public
  * chat.css -> Hoja de estilos.
  * index.html -> Página raíz.
  * chat.html -> Página del chat
### Front end
Consituido por las páginas estaticas encontradas en la carpeta public y el javaScript denominado 'chat.js'.
* index.html
  * Petición GET que permite mediante HTTP la conexión con el servidor (inicial).
  * Página constituida por texto y un botón que redirige al chat.
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P3/Wiki/index1.png)
* chat.html 
  * Página constituida por texto y un display al que se puede introducir el texto que el usuario desea enviar.
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P3/Wiki/chat1.png)
* chat.js 
  * Los elementos del interfaz, diplay y mensaje, se toman.
  * Creación del websocket que permite la conexión con el servidor.
  * Determinación del color de los mensajes enviados
  * Acción al apretar el botón (al enviar el mensaje)
    * Envío 
    * Restauración a la situación inicial del display
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P3/Wiki/chatjs1.png)
### Back end 
Constituido por los ficheros javaScript.
* chat.js

* server.js 
# Manual de usuario