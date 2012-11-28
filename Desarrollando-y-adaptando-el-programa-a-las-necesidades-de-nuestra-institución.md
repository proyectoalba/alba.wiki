<a name=" "/>

##### Tabla de Contenidos                         

[Introducción](#introducción)

[El Reto](#El Reto)

[Este tutorial es diferente](#Este tutorial es diferente)

[El Proyecto](#El Proyecto)

[¿Que hacemos hoy?](#¿Que hacemos hoy?)

<a name="introducción"/>
## Introducción 

En esta sección de la wiki-Manual de ALBA aprenderemos juntos a desarrollar y adaptar el programa a las necesidades de nuestra institución. La potencia del Proyecto ALBA radica en que tanto si detectamos en la aplicación un malfuncionamiento o vemos que alguna funcionalidad nueva o modificada se adapta mejor a las necesidades de gestión del día a día de nuestra institución, tenemos la libertad de corregir o adaptar el código fuente de ALBA como mejor nos parezca.

 Así pues, todos somos co-desarrolladores de ALBA. Esos son nuestros derechos como  miembros de la comunidad de usuarios de software libre . 

 No hay ejercicio del derecho que no colleve una responsabilidad. En el caso del software libre, como es conocido, nuestra responsabilidad es compartir con el resto de la comunidad las mejoras y cambios realizadas,
 > aportando nuestro granito de arena al arenero del cuál todos nos beneficiamos

Este tutorial es el fruto de las interacciones entre miembros de la comunidad ALBA, día a día desarrollando y adaptando el programa a las necesidades de la institución educativa con la que colaboremos.

<a name="El Reto"/>
## El Reto

Cada capítulo/día está pensado para tener una duración entorno a una hora, y será la ocasión para aprender Symfony+ALBA programando un sitio web real, desde el inicio hasta el final.

Cada día iremos agregando nuevos cambios y funcionalidades a la apliación, y sacaremos partido de este desarrollo para introducirnos en las nuevas funcionalidades de ALBA, así como buenas prácticas en el desarrollo web symfony+ALBA.

<a name="Este tutorial es diferente"/>
## Este tutorial es diferente

Recuerdas los inicios de PHP4 !? PHP fue de los primeros lenguajes de programación dedicados a la web y uno de los más sencillos de aprender.

Pero a medida que las tecnologías web evolucionan, los desarrolladores web necesitan mantenerse al día con las mejores prácticas y herramientas. El mejor modo de aprender es por supuesto leyendo blogs, tutoriales y libros. Nosotros hemos leído muchos de ellos, y muchos de ellos se quedan cortos cuando el autor empieza a proporcionar fragmentos de código como ejemplos.

Estarás probablemente acostumbrado a leer avisos del tipo :

> "Para una aplicación real, no olvides añadir validación y el correspondiente manejo de errores."

o

> "La seguridad se deja como ejercicio a realizar por el lector por su cuenta."

Cómo? Estos son asuntos serios. Quizás sean la parte más importante de cualquier fragmento de código. Y como lector, uno es abandonado a su suerte. Si tener en cuenta estas cuenta estas cuestiones, los ejemplos resultan mucho menos útiles. No puedes usarlos como un buen punto de partida ! A causa de las carencias en seguridad, código de validación, manejo de errores y testeo, simplemente por mencionar algunos.

En este tutorial, no vas a ver nunca afirmaciones de ese tipo, ya que vamos a escribir tests, gestión de errores, código de validación, y puedes tener por seguro que vamos a desarrollar una aplicación segura. Eso es debido a que Symfony es código, pero es también las mejores prácticas y como desarrollar aplicaciones profesionales. Podemos darnos ese lujo porque Symfony provee todas las herramientas necesarias para codificar estos aspectos de forma sencilla sin tener que escribir mucho código.

Validación, gestión de errores, seguridad y tests son prioridades en Symfony, así pues no nos va a tomar mucho tiempo explicar dichos conceptos. Ese es uno de los motivos principales por lo que usar un "framework" de desarrollo para proyectos reales como el Proyecto ALBA.

Todo el código que vas a leer en este tutorial es código que puedes usar en tu proyecto particular. Te animamos a copiar y pegar fragmentos de código, así como páginas enteras de él. 

<a name="El Proyecto"/>
## El Proyecto

El objetivo es demostrar como podemos usar Symfony para desarrollar aplicaciones profesionales como ALBA, elegantes y con poco esfuerzo.

Vamos a mantener en secreto los detalles del Proyecto un día  más, ya que ya tenemos suficiente para hacer hoy. Sin embargo, ya sabes el nombre hoy : Albartida.

<a name="¿Que hacemos hoy?"/>
## ¿Que hacemos hoy?

Como más adelante ya tendremos oportunidades de sobras para desarrollar una aplicación con Symfony, hoy no vamos a escribir código PHP. Pero incluso sin escribir una sola linea de código vas a entender los beneficios de utilizar un framework como Symfony simplemente al configurar un nuevo proyecto.

El objetivo del día es configurar un entorno de desarrollo y mostrar una página web de la aplicación en el navegador web. Esto incluye la instalación de Symfony, la creación de una aplicación y la configuración del servidor web.

Para ello [[seguiremos paso a paso, de forma sencilla, el proceso de instalación de ALBA en nuestro servidor de prueba|Instalación del programa]]

Figura 1. Árbol de directorios y sus contenidos

Directorio 	Descripción
apps/ 	Hospeda todas las aplicaciones del proyecto
cache/ 	Los archivos en caché
config/ 	Los archivos de configuración del proyecto
lib/ 	Las bibliotecas y clases del proyecto
log/ 	Los archivos de registro
plugins/ 	Los plugins instalados
test/ 	Los archivos de pruebas unitarias y funcionales
web/ 	El directorio raíz web (véase más adelante
