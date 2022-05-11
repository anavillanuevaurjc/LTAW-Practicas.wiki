__## DOCUMENTACION TECNICA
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

**_//-- Cargar las dependencias_**
**_const socket = require('socket.io');_**

**_const http = require('http');_**

**_const express = require('express');_**

**_const colors = require('colors');_**

**_const electron = require('electron');_**

**_const ip = require('ip');_**

**_const process = require('process');_**


**_const PUERTO = 9090;_**

**_//-- Variable para acceder a la ventana principal_**
**_//-- Se pone aquí para que sea global al módulo principal_**
**_let win = null;_**

**_//-- Creamos la variable de numero de usuarios conectados_**
**_let counter = 0;_**

**_//-- Creamos el objeto fecha_**
**_let date = new Date(Date.now());_**

**_//-- Crear una nueva aplciacion web_**
**_const app = express();_**

**_//-- Crear un servidor, asosiaco a la App de express_**
**_const server = http.Server(app);_**

**_//-- Crear el servidor de websockets, asociado al servidor http_**
**_const io = socket(server);_**

**_//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB_**
**_//-- Definir el punto de entrada principal de mi aplicación web_**
**_app.get('/', (req, res) => {_**
  **_path = __dirname + '/public/index.html';_**
  **_res.sendFile(path);_**
  **_console.log("Solicitado acceso al chat");_**
**_});_**

**_//-- Esto es necesario para que el servidor le envíe al cliente la_**
**_//-- biblioteca socket.io para el cliente_**
**_app.use('/', express.static(__dirname +'/'));_**

**_//-- El directorio publico contiene ficheros estáticos_**
**_app.use(express.static('public'));_**

**_//-- Evento: Nueva conexion recibida_**
**_io.on('connect', (socket) => {_**
  
  **_console.log('** NUEVA CONEXIÓN **'.yellow);_**
  **_//-- Incrementamos el numero de usuarios conectados_**
  **_counter += 1;_**

  **_//-- Enviar numero de usuarios al renderer_**
  **_win.webContents.send('users', counter);_**

  **_//-- Enviar mensaje de bienvenida al usuario_**
  **_socket.send('¡Bienvenido al chat!');_**

  **_//-- Enviar mensaje de nuevo usuario a todos los usuarios_**
  **_io.send('Nuevo usuario conectado');_**

  **_//-- Enviar al render mensaje de conexion_**
  **_win.webContents.send('msg_client', 'Nuevo usuario conectado');_**

  **_//-- Evento de desconexión_**
  **_socket.on('disconnect', function(){_**
    **_console.log('** CONEXIÓN TERMINADA **'.yellow);_**
    **_//-- Decrementamos el numero de usuarios conectados_**
    **_counter -= 1;_**

    **_//-- Enviar numero de usuarios al renderer_**
    **_win.webContents.send('users', counter);_**

    **_//-- Enviar mensaje de desconexión de usuario a todos los usuarios_**
    **_io.send('Un usuario ha abandonado el chat');_**

    **_//-- Enviar al render mensaje de desconexion_**
    **_win.webContents.send('msg_client', '>>> Un usuario ha abandonado el chat');_**
  **_});  _**

  **_//-- Mensaje recibido: Reenviarlo a todos los clientes conectados_**
  **_socket.on("message", (msg)=> {_**
    **_console.log("Mensaje Recibido!: " + msg.blue);_**

    **_//-- Enviar al render_**
    **_win.webContents.send('msg_client', msg);_**
    **_msg_text = msg.split(' ')[1];_**
    **_console.log(msg_text.blue);_**

    **_//-- Comprobar si el mensaje es un recurso_**
    **_let split_msg = Array.from(msg_text);_**
    **_if(split_msg[0] == "/"){_**
      **_console.log("Recurso recibido!: " + msg_text.red);_**
      **_//-- Comprobamos el recurso solicitado_**
      **_let data;_**
      **_if(msg_text == '/help'){_**
        **_data = "Comandos: <br><br>/help -> Provoca la muestra la lista de comandos existentes <br><br>/hello -> Provoca un saludo por parte del servidor <br><br>/list -> Provoca la visualización de la cantidad de participantes <br><br>/date -> Provoca la visualización de la fecha";_**
      **_}else if(msg_text == '/list'){_**
        **_data = "Número de participantes: " + counter;_**
      **_}else if(msg_text == '/hello'){_**
        **_data = "Hello";_**
      **_}else if(msg_text == '/date'){_**
        **_data = "Fecha: <br>" + date;_**
      **_}else{_**
        **_data = "Comando incorrecto";_**
      **_}_**
      **_socket.send(data);_**

    **_}else{_**
      **_//-- Reenviarlo a todos los clientes conectados_**
      **_io.send(msg);_**
    **_}_**
  **_});_**
**_});_**

**_//-- Lanzar el servidor HTTP_**
**_//-- ¡Que empiecen los juegos de los WebSockets!_**
**_server.listen(PUERTO);_**
**_console.log("Escuchando en puerto: " + PUERTO);_**

**_//------ Crear la app de electron ----_**
**_electron.app.on('ready', () => {_**
    **_console.log("Evento Ready!");_**

    **_//-- Crear la ventana principal de nuestra aplicación_**
    **_win = new electron.BrowserWindow({_**
        **_width: 600,  //-- Anchura _**
        **_height: 600,  //-- Altura_**

        **_//-- Permitir que la ventana tenga ACCESO AL SISTEMA_**
        **_webPreferences: {_**
            **_nodeIntegration: true,_**
            **_contextIsolation: false_**
      **_}_**

    **_});_**

    **_//-- Cargar interfaz gráfica en HTML_**
    **_let fichero = "index.html"_**
    **_win.loadFile(fichero);_**

    **_//-- Obtener informacion a enviar al renderizador_**
    **_//-- Obtener versiones_**
    **_v_node = process.versions.node;_**
    **_v_chrome = process.versions.chrome;_**
    **_v_electron = process.versions.electron;_**
    **_//-- Obtener arquitectura_**
    **_arch = process.arch;_**
    **_//-- Obtener plataforma_**
    **_platform = process.platform;_**
    **_//-- obtener directorio_**
    **_direct = process.cwd();_**
    **_//-- Obtener direccion IP_**
    **_dir_ip = ip.address();_**
    **_//-- Numero de usuario ya lo tenemos calculado_**
    **_//-- El puerto tambien_**

    **_//-- Reagrupar los datos a enviar_**
    **_let datos = [v_node, v_chrome, v_electron, arch, platform, direct,_**
                **_dir_ip, PUERTO, fichero];_**

    **_//-- Esperar a que la página se cargue  con el evento 'ready-to-show'_**
    **_win.on('ready-to-show', () => {_**
        **_console.log("Enviando datos...");_**
        **_//-- send(nombre evento, mensaje)_**
        **_win.webContents.send('informacion', datos);_**
    **_});_**

**_});_**

**_//Mensajes recibidos del renderizado --------_**
**_//-- Esperar a recibir los mensajes de botón apretado (Test)_**
**_electron.ipcMain.handle('test', (event, msg) => {_**
    **_console.log("-> Mensaje: " + msg);_**
    **_//-- Reenviarlo a todos los clientes conectados_**
    **_io.send(msg);_**
**_});_**

### INDEX.JS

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