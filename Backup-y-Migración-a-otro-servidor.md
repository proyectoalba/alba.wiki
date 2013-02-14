### Respaldo (Backup)

Para llevar a cabo una copia de respaldo (backup) de ALBA, habrá que tener en cuenta :

* la Base de Datos, dónde reside (en forma de tablas) la gran parte de la información introducida por los usuarios

* los archivos con configuración actual del sistema

* la carpeta que contiene los archivos que hayan podido ser subidos por los usuarios


para ello es necesario tener en cuenta los siguientes pasos:

1.-Guarde una copia de seguridad de su base de datos actual :

`# mysqldump -u su_usuario -p su_base_actual_alba > backup_alba.sql`

2.-Guarde sus archivos de configuración actual _config/databases.yml_ y _config/propel.ini_

3.-Guarde el directorio web/uploads que puede contener archivos subidos por los usuarios
 
### Migración a otro servidor

Si quiere realizar la migración de ALBA de un servidor a otro :

* Deberá realizar previamente una **copia de respaldo (backup) de ALBA**, como se indica en el anterior apartado.

* Realice una instalación en el nuevo servidor de ALBA , [[usando el procedimiento habitual|Instalación del programa]].
  
* Vuelva a configurar sus archivos de conexion a la base config/databases.yml y config/propel.ini , como se indica en [[el procedimiento habitual|Instalación del programa]].

* Ingrese a la aplicación desde su navegador. 

***

[[Posibles Errores]]

[[Ayuda Listas de Correo Soporte Desarrollo]]

***