> NOTA: el soporte a sistema privativos se ha ido reduciendo progresivamente. Las última versión comprobada es Windows XP . ATENCIÓN!  Se recomienda [[el uso de software libre|Instalación-del-programa]].
> NOTA 2: Este tutorial se considera obsoleto. La sección que hace referencia al *alba_loader.txt* no debe ser tenida en cuenta a partir de Alba 1.2.

Puede encontrar un [videotutorial (YouTube) sobre el proceso de instalación haciendo clic aquí.](http://www.youtube.com/watch?v=zFUT2boFCNE&feature=share&list=UUbQw3N7lOQqb_SwgXMK9vqQ )

     > Nota: Recordamos que el sistema ha sido probado en la versión XP y Windows 7.


### Requerimientos de hardware:

   Los requerimientos del servidor son:

     * Procesador Pentium III
     * Ram 256

   >Nota: Los requerimientos de hardware del servidor, son
   relativos a la cantidad de terminales.

   Los requerimientos para la terminal son:

     * Procesador Pentium II en adelante
     * Ram 128 en adelante (recomendado)
     * Resolución 800 x 600 mínima (recomendado 1024 x 768)


### Requerimientos de software.

   Los requerimientos del servidor son:

     * Sistema operativo Windows (probado en XP)
     * Apache 2.x
     * PHP 5
     * PHP-GD (recomendado)
     * Mysql
     * ó
     * XAMPP (sugerido en los detalles de instalación).

   Los requerimientos de la terminal son:

     * Navegador web (Firefox recomedado, sobre cualquier sistema
       operativo).

   Para la instalación del ALBA sobre Windows, es necesario
   realizar la instalación previa del Apache, MySQL y PHP (si es
   que ya no se encuentra instalado). Para facilitarla se propone
   al usuario la instalación de XAMPP, aplicación que contiene a
   las últimas tres.


### La instalación del XAMPP

   Bajar el XAMPP del sitio:
   http://sourceforge.net/projects/xampp/

   1) Una vez seleccionada la opción de "Download", será necesario
   elegir una versión para windows (XAMPP Windows), ya que existe
   también para otros sistemas operativos. Entre las que propone
   el sitio, se sugiere que se elija la versión
   xampp-win32-1.5.5-installer.exe (versión con la que fue
   probado).

   Ejecutando el archivo de instalación del XAMPP (.exe) las
   pantallas lo guiarán para una instalación exitosa. Si sigue las
   opciones predeterminadas esta aplicación se instalará en
   c:\Archivos de Programa\

   > Nota: En el momento de iniciar la instalación, recuerde estar
   en un perfil de usuario de Windows con permiso de
   administrador.

   2) Es necesario habilitar la instalación del Apache y del MySQL
   como servicio durante el proceso. Para ello, deberá tildar en
   la opción de Service Section:

   " -Install Apache as service -Install MySQL as service "

   Siga los pasos indicados, hasta finalizar la instalación con
   éxito.

   3) Finalizada la instalación, será necesario modificar el
   archivo llamado "httpd.conf" que está ubicado en: c:\Archivos
   de programa\xampp\apache\conf\httpd.conf. Para modificarlo
   ábralo en cualquier procesador de texto y borre el numeral (#)
   que se encuentra al inicio de la línea siguiente:

    # LoadModule rewrite_module modulo/mod_rewrite.so

   La línea modificada quedará entonces:

    LoadModule rewrite_module modulo/mod_rewrite.so

   Recuerde guardar los cambios al salir del editor.

   4) Deberá reiniciar al servidor Apache para que los cambios
   realizados en el archivo editado sean tomados por el XAMPP.
   Puede hacerlo a través de su panel de control, presionando el
   botón "Stop" y luego, "Start" correspondiente a ese servicio.

   > Nota: El panel de Control del XAMPP, puede ubicarlo desplegando
   la barra de inicio o desde un acceso directo creado en su
   escritorio.


### La instalación de ALBA

   Una vez instalado el XAMPP, tendrá todo el software necesario
   para poder comenzar la instalación de ALBA.

   En el hipotético caso de que encontrará algún problema durante el proceso,la comunidad del Proyecto Alba en     general y sus desarrolladores en particular agradecerán que se tome la molestia de informar del error encontrando accediendo a :

https://github.com/proyectoalba/alba/issues/new

> El Proyecto Alba se desarrolla en el seno del sistema de control de versiones de código abierto Github, creado por los _padres_ de Linux. Animamos a los usuarios y desarrollodores que a que contribuyan al crecimiento del Proyecto Alba participando desde _Github_ con sus comentarios, sugerencias, reporte de errores y contribuciones al código fuente.

   1) Cree un directorio en la raíz web, en el cual se instalará
   el sistema. En este caso, sugerimos crear el directorio con
   nombre "alba", que deberá ubicarse en el siguiente directorio
   (siempre que el xampp se haya instalado de la forma
   predeterminada).

    C:\Archivos de programa\xampp\htdocs\alba

   2) Baje el instalador (loader):

  http://alba.ourproject.org/alba-installer/dist/install/alba_loader.txt

   Al ingresar a esta dirección, se desplegará en pantalla el
   texto del programa de instalación.

   3) Renombre el archivo.

   En la misma pantalla, utilizando desde el menú del navegador
   "Guardar página como", guarde el archivo renombrando su
   extensión txt por php. El nombre del archivo descargado será
   entonces alba_loader.php

   4) Copie el archivo a un directorio accesible por el servidor
   web. En el caso del ejemplo, se trata del directorio:.

    C:\Archivos de programa\xampp\htdocs\alba

   5) Ejecute el instalador (loader) ingresando a través del
   navegador web a:

    http://localhost/alba/alba_loader.php

   6) Dé comienzo a la instalación.

   7) El programa de instalación descargará los archivos
   necesarios, hará verificaciones sobre la existencia de los
   programas requeridos y los permisos de escritura. Debe
   completar información sobre: servidor, usuario, contraseña y
   nombre de la base de datos.

   8) Complete la información: servidor: localhost; usuario: root,
   contraseña: (ninguna) y nombre de la base de datos: la que
   desee.
 

## Ingreso al sistema

   Por medio del navegador, ingrese al sistema ALBA. En el ejemplo propuesto, el ingreso se realiza a través de  [http://localhost/alba/web/principal_dev.php](http://localhost/alba/web/principal_dev.php) :

   Figura 1. ingreso al sistema

   [[/img/figura1.png]]

> Nota: Sustituya _localhost_ por su  _nombre_de_dominio_ en internet, en su caso.

   **Importante**

   Recuerde que al ingresar al sistema por primera vez estará
   habilitada únicamente la cuenta de administrador --> Usuario:
   admin y Clave: admin. A partir de allí podrá cambiar la clave y
   crear los nuevos usuarios (ver sección [[Administración]],  apartado
   "Seguridad").

   Una pantalla de bienvenida le indicará información sobre ALBA,
   así como la el detalle de las libertades que definen al
   Software Libre y posibilidades de contacto.

   Figura 2. Bienvenida al sistema

   [[/img/figura2.png]]

   Figura 2b. 4 libertades del software libre

   [[/img/figura2b.png]]


   En el vértice superior derecho de la pantalla, podrá ver el
   usuario activo (así como el detalle del establecimiento y el
   ciclo lectivo, si es que ya se encuentran ingresados y el
   sistema se utilizó con anterioridad. Ciclo y establecimiento 
   se pueden modificar sencillamente haciendo click sobre ellos).

   Figura 3. Recuadro superior

   [[/img/figura3.png]]


## Salida del sistema

   Para salir de ALBA es posible utilizar el acceso de la barra
   superior horizontal.

   Es importante haber grabado la información actual antes de
   optar por salir por medio del menú. Al salir, el sistema
   mostrará nuevamente la pantalla de ingreso al sistema (como
   para iniciar una nueva sesión con un usuario del sistema).

   Recuerde que aunque no se encuentre trabajando dentro del
   sistema, el navegador puede permanecer abierto y que, por el
   contrario, al cerrar el navegador ALBA se cerrará también.

