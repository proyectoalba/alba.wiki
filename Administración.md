BORRAR<

        5.1. General.

              5.1.1. Definir Organización
              5.1.2. Definir Establecimiento

        5.2. Configuraciones Previas

              5.2.1. Generales.
              5.2.2. Alumnos.
              5.2.3. Docentes.
              5.2.4. Calendarios y Horarios.
              5.2.5. Locaciones y Espacios.

        5.3. Seguridad.

              5.3.1. Usuario.
              5.3.2. Rol.
              5.3.3. Permiso.
              5.3.4. Módulo.
/>

   La sección Administración del menú desplegable, ofrece las
   primeras herramientas para configurar ALBA a la medida de las
   necesidades de su institución. Como se dijo, muchos de los
   datos se encuentran precargados para posibilitar un uso
   inicial. En esos casos será necesario editar esa información.
   
## General.

### Definir Organización

   [[alba.jpg|width=50px]]provee como ejemplo datos cargados del nombre y la
   descripción de la organización, que deberán ser removidos y
   completados.
    

### Definir Establecimiento

   De la misma forma, será necesario editar los datos del o los
   establecimientos con los que cuente la organización.

   > Importante: recuerde que ALBA posibilita la gestión de varios
   establecimientos de una misma organización. (Puede revisar las
   definiciones de ambos conceptos en [esta otra sección del manual](https://github.com/proyectoalba/alba/wiki/Diccionario-de-conceptos), ante cualquier
   duda).
   

## Configuraciones Previas

### Generales.

   En este tipo de configuración se incluyen los países,
   provincias, distritos escolares, categorías de IVA, Tipos de
   documento y Tipo de nivel. Recuerde que todos los datos
   precargados pueden ser modificados según la necesidad del
   establecimiento.
     

### Alumnos.

   Integra las configuraciones de:

   1) tipos de posibles bajas de alumnos: que establecen las
   posibles motivaciones de las bajas de alumnos, por ejemplo:
   pase, enfermedad etc. En este listado se ingresa el nombre del
   tipo de baja y una breve descripción explicativa. Se permiten
   acciones de edición.

   Figura 5-1. Listados de conceptos de baja.

   [[/img/figura9.png]]

   2) tipos de asistencia que utilice el establecimiento: donde se
   definen asistencia e inasistencia, un nombre corto usual y un
   valor. Este último, permite contabilizar las inasistencias que
   no son completas (el caso de media falta que se indicará como
   0,5 o en algunos establecimientos impuntualidad, etc.) Al dar
   de alta un nuevo tipo de asistencia, se debe indicar a qué
   grupo pertenece: si es asistencia (positiva) o inasistencia, y
   se define también cuál es el que quedará indicado como por
   defecto (se sugiere sea el de asistencia). Se permiten acciones
   de edición.

   Figura 5-2. Listados de tipo de Asistencia.

   [[/img/figura10.png]]

   3) escala de notas: permite definir, según el establecimiento,
   valores para la evaluación (ya sea numérica o conceptual) y si
   éstos corresponden a la categoría de "aprobado" o no de las
   actividades/materias. El "orden" indicará la sucesión en que se
   visualizarán. Tiene habilitadas las acciones de edición.

   Figura 5-3. Escala de notas.

   [[/img/figura11.png]]

   4) tipos de entrada al legajo pedagógico: clasifica la
   información textual que se ingresará en los legajos pedagógicos
   de los alumnos. Por ejemplo, puede crearse la categoría de
   "Seguimiento Docente" (ingresos de textos al legajo referidos
   al desempeño del alumno en clase) o del "Equipo de Orientación
   Escolar" (informes del equipo o del gabinete). Es posible crear
   una nueva categoría de entrada al legajo según el tipo de
   establecimiento y el nivel. (Por ejemplo, en el caso de un
   jardín de infantes puede incluirse la categoría "Entrevista
   inicial con los padres".) Permite acciones de edición.

   Figura 5-4. Tipos de entrada al legajo pedagógica.

   [[/img/figura12.png]]

   5) categorías del boletín de concepto: complementa la "escala
   de notas" (punto 3), ofreciendo definir otros ítems que
   integrarán el boletín a nivel conceptual. Los elementos, pueden
   incluirse más allá de la forma de evaluarlos (con nota, con
   comentarios textuales, etc). La carga solicita el nombre del
   ítem, y una breve descripción. Permite acciones de edición.

   Figura 5-5. Categorías del boletín de concepto.

   [[/img/figura13.png]]
     

### Docentes.

   Integra las configuraciones de:

   1) tipos de docente: permite establecer los diferentes
   categorías de docentes según el cargo, proporcionando una breve
   descripción. Posibilita acciones de edición.

   Figura 6. Tipos de docente.

   [[/img/figura14.png]]

   2) motivos de baja: se establecen las posibles motivaciones de
   las bajas de docentes, por ejemplo: renuncia, retiro, ascenso
   etc. En este listado se ingresa el nombre del tipo de baja del
   cargo y una breve descripción explicativa. Se permiten acciones
   de edición.

   Figura 7. Motivos de baja.

   [[/img/figura15.png]]
     

### Calendarios y Horarios.

   Integra las configuraciones de:

   1) Ciclos Lectivos: permite ingresar un nuevo ciclo lectivo
   indicando nombre, fecha de inicio y fin. Uno de los ciclos
   lectivos deberá ser señalizado como el actual y actuará como
   predeterminado en las futuras cargas de datos.

   Figura 8. Ciclos lectivos.

   [[/img/figura16.png]]

   2) Períodos: los períodos organizan el ciclo lectivo en partes
   (como bimestres, trimestres, etc.) Es necesario indicar los
   períodos para la incorporación de calificaciones futuras de los
   alumnos y otras visualizaciones de la información.

   Figura 9. Períodos.

   [[/img/figura17.png]]

   3) turnos: permite definir los turnos del establecimiento. En
   la carga se solicita el nombre (descripción) del turno y el
   horario de inicio y fin. Contempla el uso de acciones de
   edición.

   4) tipos de intervalo de horario escolar: definir este tipo de
   elemento, permite la construcción futura de los horarios de los
   docentes y las divisiones. Recuerde que se trata de "tipos" de
   intervalos y que la duración y ubicación de éstos se realizan
   en la sección del menú desplegable "Calendarios y Horarios -->
   Horario Escolar --> Definir horario de clases. Permite acciones
   de edición.

   Figura 10. Tipos de intervalo de horario escolar.

   [[/img/figura18.png]]

   5) feriados del año: define los feriados celebrados duranten el
   ciclo lectivo. Como existen feriados inamovibles y otros
   trasladables (así como días no laborables), la carga de los
   feriados del año permite diferenciar los que son: anuales (de
   repetición anual) y los que son inamovibles (que no se
   trasladan) en un determinado ciclo lectivo. Así pues, es
   posible definir feriados productos de situaciones particulares
   o locales que no se repiten a lo largo del año, o que no sean
   parte del calendario de feriados oficiales del país. Esta
   herramienta, cuenta con un acceso directo a la información
   oficial del país (Argentina) desde el botón: "Listado oficial".
   Permite acciones de edición.

   6) calendario de vacunas: muestra el listado de vacunas
   oficiales informadas por el Ministerio de Salud (Rep.
   Argentina), indicando nombre, descripción, período/edad en que
   se recibe y observaciones. Se tratan de datos precargados que
   permiten de todas formas su edición y actualización de ser
   necesario.

   Figura 11. Calendario de vacunas:

   [[/img/figura19.png]]
     

### Locaciones y Espacios.

   Integra las configuraciones de:

   1) tipos de locaciones: define los diferentes tipos de
   locaciones dentro de un mismo establecimiento. Existen datos
   precargados que diferencian el tipo Sede y Anexo para facilitar
   la carga, pero pueden existir más tipos según el
   establecimiento gestionado. Admite acciones de edición.

   Figura 12. Tipos de locaciones.

   [[/img/figura20.png]]

   2) tipos de espacios: define los espacios que pueden
   gestionarse en cada locación según criterios de funcionalidad.
   ALBA provee los datos del Ejemplo para facilitar la carga
   inicial, pero la herramienta admite acciones de edición.

   Figura 13. Tipos de espacios.

   [[/img/figura21.png]]
   

## Seguridad.

   Integra las configuraciones de:
    
### Usuario.

   Esta herramienta permite administrar los usuarios del sistema
   [[alba.jpg|width=50px]]. Una vez ingresado al sistema como usuario admin (que es
   creado por defecto durante la instalación), es posible crear
   nuevos usuarios que también podrán administrar todos o algunos
   de los módulos de [[alba.jpg|width=50px]]. El listado de usuarios, posee un filtro
   para la búsqueda según usuario y establecimiento, así como
   botones de barra inferior para agregar nuevos.

   Al crear un nuevo usuario se le solicitará nombre, una clave,
   e-mail, establecimiento al que pertenece, y una pregunta y
   respuesta para recuperar la clave a través del e-mail. Una vez
   creado, desde el listado de usuarios puede accederse a través
   del botón de acción "Permisos" -identificado con el ícono de un
   candado- a la herramienta que gestionará los accesos a las
   diferentes partes del [[alba.jpg|width=50px]].

   Por ejemplo, así como el admin tiene acceso a todos los
   módulos, un usuario "X" puede tener acceso únicamente al legajo
   de los alumnos o a las asistencias. Para ello, existe una
   pantalla que lista todos los posibles permisos y que ofrece la
   selección de uno o varios para cada usuario.

   Este módulo posee un sistema de flechas que posibilita la
   selección de los permisos del usuario en cuestión (Permisos
   Seleccionados) de una lista de Permisos Disponibles, donde el
   símbolo > indica el pase de un único módulo, y el >> de todos
   los disponibles.

   Figura 5-14. Tipos de espacios.

   [[/img/figura22.png]]

   Si se define que el usuario debe contar con los permisos de
   determinado rol (ver sección siguiente), al seleccionarlo en el
   cuadro superior, se informarán como posibles permisos aquellos
   asociados al rol elegido. Debe incorporarlos al listados de
   Permisos Seleccionados a través del sistema de flechas.

   > Importante :este capítulo puede sufrir modificaciones. Los cambios se
   encuentran en elaboración.
     
### 5.3.2. Rol.

   A través de esta herramienta es posible dar de alta diferentes
   perfiles para utilizar ALBA. Los role, se utilizan para asociar
   un grupo de diferentes permisos que proveen accesos definidos
   según las gestiones que realice la persona en el sistema ALBA.
   El listado de roles posibles permite acciones de edición, y su
   funcionamiento (así como la asociación con diferentes permisos)
   se establece de la misma forma que con un usuario
   (seleccionando permisos que tendrá el rol de una lista de
   posibles).

   Figura 5-15. Tipos de espacios.

   [[/img/figura23.png]]
    

### 5.3.3. Permiso.

   A través de esta herramienta se administran los permisos de
   seguridad para cada módulo que contiene ALBA. Usualmente, no es
   utilizado por el destinatario final de esta herramienta.
    
### 5.3.4. Módulo.

   Desde aquí, se administran los módulos y las credenciales que
   contiene ALBA. Usualmente, no es utilizado por el destinatario
   final de esta herramienta.
   
