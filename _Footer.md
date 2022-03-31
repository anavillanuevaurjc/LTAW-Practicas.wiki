# Documentación técnica

Una vez te encuentres en la P1 de la carpeta LTAW encontrarás una gran cantidad de elementos, unicamente se han de tener en cuenta aquellos que no se encuentren en el interior de otra carpeta.
Entre los elementos utiles encontremos:
* Archivos HTML
* Archivo CSS
* Archivo JS 
* Archivos JSON

El proyecto consiste en crear una tienda de discos donde nos ocuparemos del front-end y el back-end.
### Front end
Nos encontramos ante la parte que interactua con el usuario.
Compuesto por:
* Página princial -> index.html
* Página extra -> p1.html
* Página extra -> p2.html
* Página extra -> p3.html 
* Página extra -> add_product.html
* Página extra -> p1cookie.html
* Página extra -> p2cookie.html
* Página extra -> p3cookie.html
* Página extra -> from-shop.html
* Página extra -> respuesta_carrito.html 
* Página extra -> from-user.html 
* Página error -> login-user.html
* Página error -> respuesta_login.html
* Página extra -> error.html
* Hoja de estilos -> tienda.css
* Hoja JSON -> tienda.json
* Servidor -> tienda.js + cliente.js
Los ficheros .html estan compuestos por:
* Cabecera 
  * El formato de texto, en este caso UTF-8.
  * El título de la página.
* Cuerpo
  * Composición estetica de las diferentes páginas

### Back end 
En diseño de software el back end es la parte que procesa la entrada desde el front end.

En nuestro caso, esta compuesta por un único archivo de JavaScript llamado tienda.js , que lo ejecutaremos con node.js. Aunque también se usará un archivo cliente.js para realizar búsquedas.

En este archivo nos encontraremos lo siguiente:

1. Importación módulos --> http fs url 
2. Indicación del puerto de escucha del servidor --> 9090
3. Creación del servidor mediante el módulo http con el método createServer con una función de retrollamada 
* req --> solicitud
* res --> respuesta
4. Extraccióndel recurso 
* Comprobación del recurso, es decir, si es el raíz '/' se pasa el fichero 'index.html', en caso contrario --> 
5. Creación del nombre del recurso mediante la adición de '.' a myURL.pathname 
* Permite la búsqueda
* Del fichero a devolver, extraemos su extensión, par comprobar que tipo de dato es, y asignarle un tipo de mime.
6. Tras esto, haciendo uso del modulo fs y de su método readFyle con una función de retrollamada, hacemos control de si la página es encontrada, mensaje de 200 OK, o si no lo es, mensaje de 404 NOT FOUND en la cabecera, usando _res.writeHead()._
7. Devolvera el tipo de recurso solicitado en función de su mime, en el campo Content-Type de la cabecera, y escribiendo los datos con _res.write()_ y terminando con _res.end()_
9. Activación del servidor

# Manual de usuario
![Página principal](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P0/Wiki/p%C3%A1ginaweb1.png)

Seguir los siguiente pasos:
1. Abrir un terminal 
* Integrado en VSCode
* No integrado en VSCode
2. Escribir en el terminal:
* node tienda.js
3. Abrir navegador
* Firefox
* Chrome
4. Introducir en el navegador la dirección IP 127.0.0.1 seguida del puerto 9090
* 127.0.0.1:9090
5. En caso de no visualizar la página web correctamente repita los pasos anteriores
6. Pulsar en el enlace del producto que desee visionar
* Amaia
* Foster the people
* Supersubmarina 
7. Una vez realizado el click podrá visualizarse la página 
8. En caso de que desee volver a la página inicial pulse en la imagen del disco  
