# Errores conocidos 

[0. Error:"el campo provincia es obligatorio"(No veo imágenes ni estilos correctamente)](#0.)

[1. Parse error: syntax error, unexpected ',', expecting](#1.)

[2. Warning: require_once(PEAR.php)](#2.)

[3. Internal Server Error](#3.)

[4. Error de php.ini:](#4.)

[5. Errores 404 (Not Found):](#5.)

[6. Error 500](#6.)

[7. PHP con safe_mode = on](#7.)

[8. Limite de memoria de php](#8.)

[9. Hosting no tiene habilitado algunas funciones como ini_set](#9.)

[10. Deprecated: Function eregi() is deprecated](#10.)

[11. Pantalla en blanco al ingresar](#11.)

***

> Puede encontrar acá una lista de errores conocidos en los que se estamos trabajando para tratar de que sean corregidos en próximas versiones del software. Por favor, revise si el error que encontró se encuentra en dicha lista. Si no es el caso, la comunidad del Proyecto Alba en general y sus desarrolladores en particular agradecerán que se tome la molestia de informar del error encontrado accediendo a :

https://github.com/proyectoalba/alba/issues

> El Proyecto Alba se desarrolla en el seno del sistema de control de versiones de código abierto [Github](http://github.com). Animamos a los usuarios y desarrolladores  a que contribuyan al crecimiento del Proyecto Alba participando desde _Github_ con sus comentarios, sugerencias, reporte de errores y contribuciones al código fuente.

<a name="0."/>
## 0. Error:"el campo provincia es obligatorio"(No veo imágenes ni estilos correctamente) ##

Al cargar un nuevo alumno o docente, la aplicación nos devuelve un mensaje de error: _el campo provincia es obligatorio_ . ( videosecuencia del problema acá: http://db.tt/XxKlILrC )

Recuerde ejecutar la tarea *symfony plugin:publish-assets* . Su omisión puede ser una de las causas del problema.

En otros casos, en instalaciones realizadas en remoto desde sistemas no basados en Linux hacia servidores Linux, puede que la estructura de directorios y archivos de la aplicación no sea respetada, y quede incompleta:

[[/img/errores/ALBA - Error - Campo Provincia Obligatorio.png]]

 Ello provoca un problema con la carga de Java Scripts (JS) y hojas de estilo (CSS), reflejándose en una pérdida de la estética y el estilo de la aplicación, sin llegar a bloquear del todo su funcionamiento.

Para evitar este problema, compruebe que estén creados los enlaces simbólicos (en Linux se indican con la sintaxis _-> .._ ) 
 
    ragnarok@jola:~/public_html/alba/web$ ls -l
    total 56
    drwxr-xr-x 3 ragnarok ragnarok 4096 sep 26 14:32 css
    -rw-r--r-- 1 ragnarok ragnarok   27 feb 28  2012 error.php
    -rw-r--r-- 1 ragnarok ragnarok  766 feb 28  2012 favicon.ico
    -rw-r--r-- 1 ragnarok ragnarok  626 sep 21 17:25 htaccess.dist
    drwxr-xr-x 4 ragnarok ragnarok 4096 jun  8  2012 icalVisualizador
    drwxr-xr-x 8 ragnarok ragnarok 4096 sep 26 13:25 images
    -rw-r--r-- 1 ragnarok ragnarok  236 sep 23 18:53 index.php
    drwxr-xr-x 6 ragnarok ragnarok 4096 jun  8  2012 js
    -rw-r--r-- 1 ragnarok ragnarok  596 feb 28  2012 principal_demo.php
    -rw-r--r-- 1 ragnarok ragnarok  594 mar  2  2012 principal_dev.php
    -rw-r--r-- 1 ragnarok ragnarok   24 feb 28  2012 robots.txt
    lrwxrwxrwx 1 ragnarok ragnarok   34 ago 14 13:25 sf -> ../lib/vendor/symfony/data/web/sf/
    lrwxrwxrwx 1 ragnarok ragnarok   35 jun 13  2012 sfMediaLibraryPlugin -> ../plugins/sfMediaLibraryPlugin/web
    lrwxrwxrwx 1 ragnarok ragnarok   52 ago 14 13:25 sfPropelPlugin -> ../lib/vendor/symfony/lib/plugins/sfPropelPlugin/web
    lrwxrwxrwx 1 ragnarok ragnarok   57 ago 14 13:25 sfProtoculousPlugin -> ../lib/vendor/symfony/lib/plugins/sfProtoculousPlugin/web
    drwxr-xr-x 2 ragnarok ragnarok 4096 jun  8  2012 tmp
    -rw-r--r-- 1 ragnarok ragnarok  391 feb 28  2012 unavailable.html
    drwxrwxrwx 5 ragnarok ragnarok 4096 sep 23 17:44 uploads

Si tenemos acceso al terminal de comandos del servidor en que está alojado nuestro Proyecto Alba, podemos resolver el problema sencillamente como [nos muestran en esta conversación sliria y ftoledo](https://github.com/proyectoalba/alba/issues/25)

Alternativamente, podemos reparar la inconsistencia de los enlaces simbólicos copiando las carpetas a las que apuntan en el directorio web. En este caso es fundamental reemplazar el archivo-enlace simbólico dañado por el directorio (y su contenido) al que este apuntaba desde el directorio /web :

- sf -> ../lib/vendor/symfony/data/web/sf/
- sfMediaLibraryPlugin -> ../plugins/sfMediaLibraryPlugin/web
- sfPropelPlugin -> ../lib/vendor/symfony/lib/plugins/sfPropelPlugin/web
- sfProtoculousPlugin -> ../lib/vendor/symfony/lib/plugins/sfProtoculousPlugin/web

De esta forma se restablecen las imágenes y estilos correctamente de la apliación web.

<a name="1."/>
## 1. Parse error: syntax error, unexpected ',', expecting ##

Si visualiza este error (por ejemplo ejecutar desde la línea de comandos el symfony):

    Parse error: syntax error, unexpected ',', expecting '(' in /var/www/alba/alba/bin/symfony.php on line 19

Se debe a que no tiene instalado el cliente para línea de comando de php5. (ej: paquete en debian php5-cli)
También puede deberse a que esté usando php4.

<a name="2."/>
## 2. Warning: require_once(PEAR.php) ##

    Warning: require_once(PEAR.php): failed to open stream: No such file or directory in /var/www/alba/dist/phing.sandbox/lib/Zip.php on line 21
    Fatal error: require_once(): Failed opening required 'PEAR.php' (include_path='/var/www/alba/alba/lib:/var/www/alba/alba/apps//lib::/var/www/alba/dist/symfony-0.6.2/lib/vendor:/var/www/alba/alba/bin/../lib:bin/lib:.:/usr/share/php:/usr/share/pear') in /var/www/alba/dist/phing.sandbox/lib/Zip.php on line 21

Se debe a que no tiene instalado Pear (ej: paquete de debian php-pear)

<a name="3."/>
## 3. Internal Server Error ##

Si al entrar al sitio visualiza este error:

    Internal Server Error

Para poder resolver mejor este error debe correr el sistema en modo **debug**
recuerde verificar el log de error del apache.
Para usar el sistema en modo **debug** tiene que usar como URL http://servidor/principal_dev.php

> **Nota:** Puede ser que no tenga permisos desde el APACHE para usar *.htaccess*.
Puede verificarlo encontrando: Options not allowed here** en el log de error:

    ntbkragnarok:~# cat /var/log/apache2/error.log

> **Nota:** Es posible que no tenga instalado el mod_rewrite en el servidor apache.
(en Apache 2 generalmente viene instalado, sólo que no está habilitado por defecto)
para activar el modulo:

    ntbkragnarok:~# a2enmod rewrite
    Module rewrite installed; run /etc/init.d/apache2 force-reload to enable.
    ntbkragnarok:~#

Luego debe reiniciar el Apache para que el módulo se active.
Otro posible error es que no tenga configurado en el Apache la opción:

    AllowOverride All

**Nota:** recuerde que estas acciones se deben realizar como usuario **root** en el sistema.

<a name="4."/>
## 4. Error de php.ini: ##

    Configuration file "/home/vlad/alba/alba/data/symfony/config/php.yml"
    specifies that php.ini "magic_quotes_gpc" key must be set to "".
    The current value is "1" (php.ini location: "/etc/php5/apache2/php.ini"). [err0001]

A partir de la versión de symfony 0.6.3 es necesario cambiar la configuración del php.ini.
(si no tiene acceso sobre ese archivo, debe hacerlo desde un .htaccess)

<a name="5."/>
## 5. Errores 404 (Not Found): ##

Si bien debe tener instalado el mod_rewrite del Apache, compruebe que en la configuración del virtual host, en el directorio, tenga la opción *AllowOverride All* para que sean procesadas las directivas del archivo .htaccess.

<a name="6."/>
## 6. Error 500 ##

Por favor compruebe si en el log del apache encuentra el siguiente texto:

    directorio/.htaccess: Options not allowed here

Si lo encontró, la solución es que use el siguiente en el vhost:

    Options Indexes ExecCGI Includes SymLinksIfOwnerMatch
    AllowOverride Indexes AuthConfig FileInfo Limit

<a name="7."/>
## 7. PHP con safe_mode = on ##

Si esta corriendo php con la opción *safe_mode = on* y obtiene mensajes de warning acerca de no poder usar *chmod* o *mkdir*; deberá evaluar el poder cambiar esa opción, debido a que en ciertos lugares del sistema se utilizan crear directorios (Eje Biblioteca de archivos).

<a name="8."/>
## 8. Limite de memoria de php ##

Algunos de los paquetes de instalación del tipo LAMP o XAMP como diferentes versiones de php contiene por defecto un límite de memoria de ejecución de los scripts muy bajo para correr el sistema de Gestión Educativa Alba.
Si ud. visualiza el siguiente error, por ejemplo al ejecutar la instalación automática con el alba_loader:

    Fatal error: Allowed memory size of 8388608 bytes exhausted (tried to
    allocate 7077995 bytes) in alba_loader.php on line 268

Significa que debe aumentar el valor mencionado.

La forma de corregir ésto, es modificar la opción de php (en el archivo php.ini)
donde dice:

    memory_limit = 8M      ; Maximum amount of memory a script may consume (8MB)

por :

    memory_limit = **64M**  ; Opcion modificada!

Con 32mb como valor debería alcanzar, si aún no alcanza, puedes pasar a 64M que es más que suficiente.

**Nota:**

El archivo php.ini puede buscarlo en:

 - Debian o derivados:  /etc/php5/
 - Windows: c:\windows\php.ini
 - Lamp en Linux: /opt/lampp/etc

<a name="9."/>
## 9. Hosting no tiene habilitado algunas funciones como ini_set ##

El error que muestra en pantalla es:

    Warning: ini_set() has been disabled for security reasons in lib/symfony/util/sfCore.class.php on line 188
    Warning: ini_set() has been disabled for security reasons in cache/principal/prod/config/config_bootstrap_compile.yml.php on line 138

    Fatal error: Call to undefined function class_implements() in cache/principal/prod/config/modules_default_config_filters.yml.php on line 14

Hasta el momento la única solución que existe es cambiar de hosting o pedir que habiliten esas funciones.
El problema este es que Symfony necesita estas funciones para poder actuar correctamente.

<a name="10."/>
## 10. Deprecated: Function eregi() is deprecated ##

[Leer mas](http://devthought.com/tumble/2009/06/fix-ereg-is-deprecated-errors-in-php-53/)

Gracias Héctor González por enviar la solución

<a name="11."/>
## 11. Pantalla en blanco al ingresar ##

Una de las posibles causas de éste error es que no se tenga acceso para escribir en los directorios **cache** y **log** que se encuentran en la raíz del proyecto.
Verificar que tenga los permisos suficientes para crear archivos en esos dos directorios para el usuario que se ejecuta el servidor web (*www-data* en debian/ubuntu, *httpd* en fedora/redhat).

Pruebe ejecutar la tarea *symfony project:permissions*

Siempre intente ejecutar el sistema el modo depuración cuando ocurre éste problema como se indica en la sección de [[Reporte de Errores]].




