Si se quiere se puede modificar fácilmente algunos elementos del diseño de Alba, mediante sustitución de los archivos correspondientes.

## Modifica la cabecera

La imagen de cabecera _(Header)_ puede ser sustiuida por otra. Basta con localizarla en la siguiente ruta de archivo :

    /alba/web/images/gui/index_1x1.png


## Modificar el icono de página

Un [favicon](http://es.wikipedia.org/wiki/Favicon), del inglés favorites icon (icono de favoritos), también conocido como icono de página, es una pequeña imagen asociada con una página o sitio web.
El favicon del Proyecto Alba puede modificarse de forma sencilla, simplemente sustituyendo el archivo :

    /alba/web/favicon.ico

## Modificar el juego de iconos

Si se desea modificar el juego de iconos de la aplicación, bastará con sustituirlos por el nuevo juego iconos en el directorio correspondiente :

    /alba/web/images/small

## Modificar el texto que aparece en la barra del navegador

Dicho texto será usado también al abrir el Proyecto ALBA en una pestaña nueva, o en el caso de guardar como _Favoritos_ . Si se desea modificarlo se debe editar el archivo _apps/principal/config/view.yml_ y cambiar el texto en donde dice _title_ .

Después hay que limpiar la cache de symfony desde la línea de comandos, 

    jordi@jorbian:/var/www/alba$ ./symfony clear-cache


