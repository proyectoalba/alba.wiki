Lo habitual en los planes de Hosting más populares es que, por motivos de seguridad no se proporcione al cliente el acceso al servidor mediante protocolo SSH. En este caso, alternativamente podemos realizar la instalación mediante la transferencia de archivos (protocolo FTP), "subiendo" de forma sencilla la aplicación al servidor que la va a alojar desde nuestra computadora. Previamente deberemos haber armado en dicho servidor la base de datos del Proyecto Alba.

Ello no debería ser un obstáculo para poder instalar el Proyecto Alba en nuestro Hosting preferido.

>Aprovechamos la ocasión para mencionar que en http://pressenter.com.ar ofrecemos ese mismo servicio a un costo popular. Al contratarlo estarás apoyando la sustentabilidad del Proyecto Alba!


## Instalación previa de forma local en nuestra computadora

Seguir el procedimiento habitual para instalar el [Proyecto Alba en nuestra computadora (localhost), siguiendo el paso a paso](Instalación-del-programa)

## Volcado de la base de datos de Alba

De forma similar a como haríamos para hacer un backup, procedemos al volcado de la base de datos

    # mysqldump -u su_usuario -p su_base_actual_alba > backup_alba.sql

> También es posible realizarlo via interfaz web de herramientas como [phpMyAdmin](http://es.wikipedia.org/wiki/PhpMyAdmin), mediante la opción _exportar_


## Subida de la base datos local al Hosting

Mediante [phpMyAdmin](http://es.wikipedia.org/wiki/PhpMyAdmin) _importamos_: la base datos ( _backup_alba.sql_ ) que generamos en el paso anterior.Con esta sencilla operación hemos armado la base de datos del Proyecto Alba, en el servidor al que se podrá acceder a la aplicación web desde que cualquier punto de Internet.


## Subida de los archivos del programa via FTP al Hosting

A continuación mediante cualquier aplicación de transmisión de ficheros (FTP), nuestra preferida es [FileZilla]((http://es.wikipedia.org/wiki/Filezilla), procedemos a subir los ficheros de la aplicación, desde nuestro disco duro al servidor del servicio de Hosting al que confiamos la publicación.

Una vez finalizada la transmisión de archivos, el Poyecto Alba debería estar accesible para todos y todas en Internet, tecleando la dirección web pertinente en nuestro navegador. Por ejemplo :

    http://midominio.com/ [alba]./..[web]

