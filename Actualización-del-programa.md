**Version 1.1 --> 1.2**

Es necesario tener en cuenta los siguientes pasos:

* Guarde una copia de seguridad de su base de datos actual :

`# mysqldump -u su_usuario -p su_base_actual_alba > backup_alba.sql`

* Guarde sus archivos de configuración actual config/databases.yml y config/propel.ini

* Guarde el directorio web/uploads que puede contener archivos subidos por los usuarios
  
* Cargar el archivo .sql para actualizar la estructura de la base de datos: 

`# mysql -u su_usuario -p su_base_actual_alba < data/sql/db-1.1-1.2.sql`

* Realice una instalación limpia, [[usando el procedimiento habitual|Instalación del programa]] , no solo alcanza con sobreescribir todos los archivos porque hay archivos que ya no existen y no deberian quedar en su aplicación.
  
* Vuelva a configurar sus archivos de conexion a la base config/databases.yml y config/propel.ini
 
* Compruebe los permisos:

`# ./symfony fix-perms`

* Borre el cache actual

`# ./symfony clear-cache`

* Ingrese a la aplicación desde su navegador. 

***

[[Posibles Errores]]

[[Ayuda Listas de Correo Soporte Desarrollo]]

***