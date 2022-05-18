![Portada](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P0/Wiki/portada.jpg)

 # Índice

1. Documentación técnica

2. Manual de usuario

3. Mejoras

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
Constituido por el siguiente fichero javaScript.
* server.js 
Pasos realizados:
1. Importación de los módulos a utilizar
* socket
* http
* express
* colors
2. Determinación del puerto en el que escucha el servidor
3. Creación de un servidor web
* Creación de una aplicación web mediante express()
* Creación de un servidor asociado a la aplicación anterior
* Creación del servidor de websockets (asociado al servidor web)
4. Definición de los puntos de entrada de la aplicación web 
* index.html
5. Gestión de sockets io mediante eventos:
   * Nueva conexión.
   * Desconexión. 
   * Mensaje. 
Se dan dos tipos de mensajes:
* Comunes a todos los clientes
  * io.send(mensaje)
* No comunes a todos los clientes -> Comandos
  * socket.send(mensaje)
Se dan cuatro tipos de comandos:
* Los comandos empiezan por /
  * /help
  * /list
  * /hello
  * /date
  * /otros <- Incorrecto
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P3/Wiki/server1.png)
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P3/Wiki/server2.png)
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P3/Wiki/server3.png)
# Manual de usuario
Para el disfrute del chat se han de seguir los siguientes paso:
1. Instalar en el PC, por el terminal, los siguientes paquetes de node que permiten el funcionamiento de la aplicación.
* npm install websocket
* npm install socket.io
* npm install express
* npm install colors 
2. Ejecutar en el terminal el siguiente comando:
* node server.js 
Esta acción permite lanzar el servidor de la aplicación.
3. Abrir navegador e introduce la dirección localhost (127.0.0.1) junto al puerto 9090 del siguiente modo:
* 127.0.0.1:9090
4. Para entrar al chat has de pulsar el botón que encontramos en la página principal
* Página principal
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P3/Wiki/index2.png)
* Chat tras pulsar 'Entrar'
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P3/Wiki/chat2.png)
5. Envío de mensajes 
Escribir los mensajes en la barra cuyo interior contiene el texto 'Escribir mensaje'.
6. Tipos de mensajes
Existen dos tipos de mensajes. 
* Mensajes hacia el resto de integrantes del chat 
* Mensajes hacia el servidor
  * Todos aquellos mensajes que se inicialicen con '/'
  * Debe tenerse en cuenta que todos los mensajes que comiencen por el caracter anterior serán interpretados como comandos hacia el servidor, es decir, que en caso de que no existan serán interpretados como mensajes no válidos hacia el servidor. 
  * Comandos existentes 
    * /help
    * /list
    * /date
    * /hello
7. Indicar nickname
Escribir el nick en la barra cuyo interior contiene el texto 'Introduce tu nick..' y enviar, ya que en caso contrario no será captado por el programa. En caso de que no indiques un nickname se usará el predeterminado, es decir, 'unknown'.

# Mejoras
* Diferenciación de usuarios mediante el uso de nicknames
* Sonido en el envío del mensaje

![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P3/Wiki/mejora1.png)


# Licencia 

![Licencia](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P0/Wiki/licencia.png)
