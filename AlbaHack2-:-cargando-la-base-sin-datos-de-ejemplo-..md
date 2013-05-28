El Proyecto Alba se presenta, una vez finalizado su proceso de instalación estándar, con unos datos de ejemplo que nos permiten hacernos una mejor idea de la funcionalidad del sistema desde el primer momento.

En ocasiones podemos no querer cargar esos datos de ejemplo, y pasar a trabajar directamente con los datos propios (alumnos, docentes, horarios, etc...) de nuestro centro escolar. Para ello bastará con realizar lo siguiente durante el proceso de instalación, borrar el archivo _datos_ejemplo.yml_ . O tal cual borrar el directorio que lo contiene.

    ...www/alba/data/fixtures/ejemplo1 

antes de lanzar el comando con el que termina la instalación

    ./symfony propel:build-all-load
