## Requisitos básicos

La implementación del proyecto deberá basarse obligatoriamente en el patrón de diseño MVC (Modelo-Vista-Controlador) utilizando la versión 8 del framework Laravel. Se utilizará preferentemente Laravel UI con Bootstrap como Starter Kit, aunque también podrá emplearse Laravel Breeze con Tailwind CSS.

La aplicación será de temática libre y deberá estar constituida por tres secciones totalmente diferenciadas: una **vista genérica** para cualquier visitante, otra para  **usuarios registrados** y la de **administración**. A las dos últimas se accede mediante nombre de usuario y contraseña, debiendo realizarse en todo momento un **correcto control de sesiones** y protección de rutas a través de **middlewares**. Además, deberá incluir todo lo estudiado en clase (agrupación de rutas, plantillas, herencia de plantillas, componentes dinámicos, etc.), además de paginación con Laravel y aquellas características adicionales que se deseen añadir.

El código del proyecto, que deberá seguir los [estándares de estilo para PHP](https://www.php-fig.org/psr/), se subirá **obligatoriamente** a un repositorio de Github y se actualizará periódicamente cada semana. La aplicación finalizada se desplegará obligatoriamente en un hosting externo y, además deberá estar convenientemente documentada, debiéndose justificar en todo caso las decisiones tomadas.

Cualquier otro aspecto no contemplado en estas instrucciones deberá consultarse previamente al profesor.

## Persistencia de datos

Se utilizarán los motores **MariaDB** o **MySQL**. Sea como sea, la base de datos deberá contar, como mínimo con **5 tablas**, entre las que debe encontrarse la correspondiente a los usuarios. En el repositorio del proyecto deberá incluirse obligatoriamente el **esquema E/R**.
La base de datos se deberá crear utilizando las herramientas que proporciona el framework (migraciones, seeders y factorías) y no directamente sobre PHPMyAdmin o desde consola.

## Anteproyecto

Tomadas las decisiones pertinentes, y antes de comenzar el desarrollo, deberá presentarse al profesor un anteproyecto en la fecha indicada en las instrucciones generales del proyecto, donde se especifique en términos generales los **objetivos** del proyecto, **temática**, **título**, **mockup**, etc. Éste se desarrollará en el **README** del repositorio de Github que se cree para el proyecto, que no deberá comenzarse hasta obtener el visto bueno del equipo docente. 

## Requisitos opcionales

* Se valorará positivamente la correcta utilización del lenguaje, así como el uso de Breeze (con Tailwind CSS) o Jetstream (con Tailwind CSS o Bootstrap), además de aquellos aspectos del framework que completen los contenidos impartidos y amplíen la funcionalidad de la aplicación.
* Se podrá completar la aplicación utilizando **componentes dinámicos** basados en [Vue.js](https://vuejs.org)  y [Axios.js](https://es.vuejs.org/v2/cookbook/using-axios-to-consume-apis.html) para la comunicación asíncrona en background.