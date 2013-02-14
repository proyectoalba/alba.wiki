> Página en construcción !

> El Proyecto Alba se basa en el framework de programación PHP **Symfony** _(v1.2)_ , que viene embebido en el propio software. Para conocer Alba en profundidad es de gran ayuda saber manejar **Symfony**. Hay un estupendo tutorial sobre ello en http://symfony.com/legacy/doc/jobeet/1_2/es/01?orm=Doctrine

Para instalar Alba y publicarlo desde nuestro sitio Web, conviene fijarse bien en el apartado relativo a ello, al final de la página del tutorial de Symfony, que reproducimos a continuación.

> Sustituyase _jobeet_ (el proyecto genérico del mencionado tutorial) por  _proyectoalba_ , para adaptarlo a nuestro entorno de trabajo.

## Configuración del Servidor Web: La forma segura

Una buena práctica web es poner bajo el directorio raíz web sólo los archivos a los que necesita tener acceso el navegador web: las hojas de estilo, JavaScripts, o imágenes. Te recomendamos almacenar estos archivos en el subdirectorio web de un proyecto symfony.
Si echas un vistazo a este directorio, encontrarás algunos sub-directorios para los recursos web y los dos archivos de los controladores frontales. Los controladores frontales son los únicos archivos PHP que necesitan estar bajo el directorio raíz web. Todos los demás archivos PHP se pueden ocultar del navegador, la cual es una buena idea en lo que respecta a seguridad.
La configuración del Servidor Web

Ahora es el momento de cambiar tu configuración de Apache para que el nuevo proyecto sea accesible para el mundo.
Busca y abre el archivo de configuración httpd.conf y añade la siguiente configuración al final:

> Asegúrate de tener sólo una vez esta línea en su configuración

NameVirtualHost 127.0.0.1:8080

>Esta es la configuración de Jobeet
Listen 127.0.0.1:8080

<VirtualHost 127.0.0.1:8080>

  DocumentRoot "/home/sfprojects/jobeet/web"

  DirectoryIndex index.php

  <Directory "/home/sfprojects/jobeet/web">

    AllowOverride All

    Allow from All

  </Directory>

  Alias /sf /home/sfprojects/jobeet/lib/vendor/symfony/data/web/sf

  <Directory "/home/sfprojects/jobeet/lib/vendor/symfony/data/web/sf">

    AllowOverride All

    Allow from All

  </Directory>

</VirtualHost>

El alias /sf le da acceso a las imágenes y los archivos JavaScript necesarios para adecuadamente mostrar las páginas symfony por defecto y la barra de herramientas de depuración web.
En Windows, es necesario sustituir la linea Alias con algo como:

> Alias /sf "c:\development\sfprojects\jobeet\lib\vendor\symfony\data\web\sf"

Y /home/sfprojects/jobeet/web debería ser sustituida por:

> c:\development\sfprojects\jobeet\web

En esta configuración, Apache escucha en el puerto 8080 de tu máquina, por lo que el sitio web de Jobeet será accesible en la siguiente URL:

> http://localhost:8080/

Puedes cambiar 8080 por cualquier número mayor que 1024, ya que no se requieren derechos de administrador en esos puertos.

### Configurar un nombre dedicado de dominio para Jobeet

Si eres el administrador de tu equipo, es mejor configurar un virtual host en lugar de añadir un nuevo puerto cada vez que se inicia un nuevo proyecto. En lugar de añadir un puerto y agregar una declaración Listen, elige un nombre de dominio y añade la declaración ServerName:

> This is the configuration for Jobeet

<VirtualHost 127.0.0.1:80>

  ServerName jobeet.localhost

  <!-- same configuration as before -->

</VirtualHost>

El nombre de dominio jobeet.localhost tiene que ser declarado localmente. Si se ejecuta un sistema Linux, que tiene que hacerse en el archivo /etc/hosts. Si ejecuta Windows XP, este archivo se encuentra en el directorio C:\WINDOWS\system32\drivers\etc\.

Añade la siguiente línea:

> 127.0.0.1         jobeet.localhost

### Probar la nueva configuración

Reinicia Apache, y comprueba que ahora tienes acceso a la nueva aplicación abriendo un navegador y escribiendo http://localhost:8080/index.php/, o http://jobeet.localhost/index.php/ dependiendo de la configuración de Apache que has elegido en la sección anterior.


***
[[Posibles Errores]]

[[Ayuda Listas de Correo Soporte Desarrollo]]
***