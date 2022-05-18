![Portada](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P0/Wiki/portada.jpg)

 # Índice

1. Documentación técnica

2. Manual de usuario

3. Mejoras

## DOCUMENTACION TECNICA
1. Archivos necesarios

![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P4/wiki/4.png)
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P4/wiki/5.png)

* node_modules. Se encuentran los módulos instalados en node.
* package-lock + package. Se encuentran las dependencias del programa.
* main.js. Programa principal del procesado principal de la web (servidor).
* public: Es exactamente igual que el de la Práctica 3.
* index.html. Archivo html del proceso de renderizado.
* index.js. Archivo js del proceso de renderizado.
* index.css. Archivo css del proceso de renderizado.

### MAIN.JS
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P4/wiki/6.png)
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P4/wiki/7.png)
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P4/wiki/8.png)

### INDEX.JS

![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P4/wiki/9.png)

## MANUAL DE USUARIO 

1. Instalar los siguientes paquetes de node en la ruta de la carpeta donde se encuentra la práctica:

* npm i websocket
* npm i socket.io
* npm i express
* npm i colors
* npm i electron
* npm i ip
* npm i process

2. Tras la instalación de los paquetes, abrir el terminar integrado en VSCode y escribir el siguiente comando:

* npm start electron

3. Tras esto, se iniciará el servidor de nuestro servidor chat y se nos abrirá la aplicación electron, la cual contiene información extra.

![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P4/wiki/1.png)

4. Abrir un navegador e introducir la dirección IP (127.0.0.1) y el puerto donde se escucha el servidor (9090) en la URL 

* 127.0.0.1:9090

5. Una vez escritor los mensajes usar ENTER para enviar. Existen dos tipos de mensajes:

* Para otros clientes 
* Para el servidor 
  * Aquellos que comienzan con '/' están destinados al servidor. Entre los comandos válidos se encuentran:
    * El comando '/help' indica los comandos válidos y sus funcionalidades


![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P4/wiki/2.png)

6. Pulsar el botón 'message' para enviar un mensaje desde el servidor

![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P4/wiki/3.png)

## MEJORAS

* QR que nos permite conectarnos


# Licencia 

![Licencia](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P0/Wiki/licencia.png)