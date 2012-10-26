### Respaldo backup

Es necesario tener en cuenta los siguientes pasos:

* Guarde una copia de seguridad de su base de datos actual :

`# mysqldump -u su_usuario -p su_base_actual_alba > backup_alba.sql`

* Guarde sus archivos de configuración actual config/databases.yml y config/propel.ini

> IMPORTANTE: Guarde el directorio web/uploads que puede contener archivos subidos por los usuarios
 
### Migración a otro servidor

* Realice una instalación en el nuevo servidor de ALBA , [[usando el procedimiento habitual|Instalación del programa]].
  
* Vuelva a configurar sus archivos de conexion a la base config/databases.yml y config/propel.ini , como se indica en [[el procedimiento habitual|Instalación del programa]].

* Ingrese a la aplicación desde su navegador. 