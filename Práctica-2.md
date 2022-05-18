![Portada](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P0/Wiki/portada.jpg)

 # Índice

1. Documentación técnica

2. Manual de usuario

# Documentación tecnica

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
1. Importación de los modulos necesarios 
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js1.png)
 2. Importación del fichero .json con la información de siguiente información:
* productos
* usuarios 
* pedidos 
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js2.png)

3.1 Creación de un nuevo Json que contiene unicamente el nombre de los productos 

3.2 Lectura de un fichero Json en el que se introducen las búsquedas realizadas 
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js3.png)
4. Creación del servidor e inicialización de variables
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js4.png)
5.1 Si se trata del documento raíz se obtienen sus contenidos

5.2 Si se trata de la petición procesar nos encontramos ante el Login 
* Usamos un contador para determinar si el login se ha realizado correctamente 
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js5.png)
6. Si se trata de la petición carrito nos encontramos ante la compra 
* Tomamos el usuario y el producto de las cookies 
* Tomamos la dirección y la tarjeta del formulario recibido
* Si alguno de los parametros esta vacio no será válido 
* Si todos los parametros han sido rellenados se introducirá un nuevo objeto en el Json con los datos indicados 

Nota: Los contadores utilizados son necesarios para personalizar los HTML
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js6.png)
7. Si se trata de la petición acceso nos encontramos ante el registro 
* Inscripción correcta (Todos los parametros son resibidos) -> Se creará nuevo objeto en el Json y se introducirá la información del usuario
* Inscripción incorrecta (No todos los parametros son recibidos)
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js9.png)
8. Troceado del resto del HTML que no sean el Index y peticiones GET
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js10.png)
9. Antes de la lectura en ciertos HTML son necesarios datos tomados en el Json 
* Páginas individuales de los productos 
* Formulario de compra 
> * Si hay cookies de usuario y producto podrá optarse a realizar la compra, en caso contrario no
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js11.png)
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js12.png)
10. Las búsquedas depende de 3 filenames

10.1. Si nos encontramos antes './productos' hemos de observar en el array de productos y comparar los parametros introducidos por el usuario con el array de productos. En caso de encontrarse similitudes se introducirán en el Json de búsquedas 

10.2. Si nos encontramos ante './cliente.js' se trata del javascript 
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js13.png)

10.3. Si nos encontramos ante './busqueda' se ha de comprobar si el ultimo elemento del Json de busquedas se corresponde con uno de los tres productos para lograr enviarlo a la página propia del producto y obtener sus datos del Json
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js14.png)
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js15.png)
11. Lectura asíncrona
11.1. Página principal 
* Adición de espacio en blanco en el fichero Json de búsquedas, ya que el usuario debe introducir el producto deseado 
* Sesión no inicializada

> * cookie no definida 

* Sesión inicializada

> * cookie definida o contadorA != 0

![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js16.png)

11.2. Páginas de los productos
* Se ha de modificar el HTML con la información del Json
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js17.png)

11.3. Login 
* Si se ha realizado correctamente nos llevara a la página principal con mensaje personalizado, pero en caso contrario volveremos a la página login 
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js18.png)

11.4. Adición del producto al carrito mediante cookies
* Se ha de tener en cuenta si la cookie usuario es distinta de null 
> * cookie == null -> Mensaje personalizado
> * cookie != null -> Mensaje personalizado 
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js19.png)

11.5. Proceso de compra
* En el formulario se ha de indicar el usuario y el producto, por tanto, si no hay cookies de usuario y producto no hay mensaje
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js20.png)

11.6. Respuesta al fichero de compra
* El contadorC permite determinar si todos los parametros de la compra han sido dados 
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js21.png)

11.7. Mensaje
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js22.png)

11.8. Mensaje 
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/js23.png)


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
9. Registro 
* En la página podemos, bajo las búsquedas, podemos encontrar un icono con un '+'. Si pulsamos sobre el nos llevará a la página de registro.
* Parametros necesarios para realizar el registro:
  * Nombre
  * Nombre usuario
  * Correo electronico
  * Contraseña
Nota: para un correcto registro es necesario que todos los parametros sean rellenados
10. Login
* En la página podemos, bajo las búsquedas, podemos encontrar un icono con un amarillo y morado. Si pulsamos sobre el nos llevará a la página de registro.
* Unicamente es necesario introducir el nombre del usuario y la contraseña para acceder al mismo
Nota: si ya has accedido a tu usuario no podrás volver a la página de login 
11. Búsquedas
* Las búsquedas permiten localizar el producto que estamos buscando. En este caso nos muestra los productos de la página y una vez introducidos 2 caracteres que se asemejen a uno de los produtos podremos acceder a la página del mismo dando a enviar. 
12. Añadir al carrito
* En la página propia de cada producto podemos encontrar un botón 'AÑADIR AL CARRITO' que nos llevará a un nueva página para que indiquemos mediante la pulsación el producto que se desea añadir al carrito. 
Nota: Para añadir al carrito es necesario estar registrado, ya que en caso contrario no se añadira el producto, aunque esto se nos indicará en un nueva página (tanto si la compra ha sido realizada de manera satisfactoria como si no)
13. Compra
* En la página podemos, bajo las búsquedas, podemos encontrar un icono con un carro. Si pulsamos sobre el nos llevará a la página de finalización de la compra. 
* Si estamos registrados y el resto de parametros (producto, dirección de envío y tarjeta) han sido indicados podremos realizar la compra de manera satisfactoria y en caso contrario se nos indicará que no se ha podido.


# Documentación tecnica
* Contraseña
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/contra1.png)
![](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P2/Wiki/contra2.png)



# Licencia 

![Licencia](https://github.com/anavillanuevaurjc/LTAW-Practicas/blob/main/P0/Wiki/licencia.png)