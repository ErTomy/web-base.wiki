
#### config.php ####

Fichero que almacena la configuración básica del proyecto con las siguientes constantes:

* BASE_URL: constante que identifica la url base de la web
* DEBUG: activa o desactiva la depuración de rutas, plantillas y variables
* CACHE: tiempo de cache de las páginas en segundos
* ERROR_404: página por defecto cuando no encuentra la ruta
* LANG: el metadato lang que se añade a la cabecera
* LOCALITY: el metadato locality que se añade a la cabecera
* AUTHOR: el metadato author que se añade a la cabecera
* ORGANIZATION: el metadato organization que se añade a la cabecera
* ICON: el favicon que tendra la web
* FROM: email remitente de los correos que se mandan
* SECRET: clave por la que se generarán los tokens usados en los formularios
* ADMINUSER: usuario para acceder al administrador
* ADMINPASS: contraseña para acceder al administrador

#### config/redirecciones.json ####

Array de urls "antiguas" y a donde deben ser redirigidas mediante __HTTP/1.1 301 Moved Permanently__ 

#### config/rutas.json ####

Array con todas las rutas disponibles en la web, indicando los siguientes parámetros obligatorios:

* plantilla: indica el fichero php que cargará la página y deberá estar localizado dentro de la carpeta plantillas
* sitemap_priority: prioridad que se le dará a la página en el sitemap.xml
* sitemap_changefreq: frecuencia de refresco de la página en el sitemap.xml
* parametros: parámetros opciones que puede tener la página (title, description, keywords)

#### config/variables.json ####

Array con variables que se van a poder usar desde las plantillas usando la llamada **echo $this->__var('NOMBRE DE LA VARIABLE');**

#### config/formularios.json ####

Array con los formularios que se validan y envían con la clase Formulario.php

#### sitemap.php ####

Fichero que genera el sitemap.xml a partir del fichero de rutas

#### /cache ####

Directorio donde se almacenan los ficheros de cache.

#### /class ####

Directorio donde se almacenan las clases. En caso de necesitar crear nuevas lo ideal es crearlas aquí

#### /comentarios ####

Directorio donde se almacenan en formato json los comentarios de cada página

#### /plantillas ####

Directorio donde se almacenan las plantillas. En caso de tener una plantilla en el directorio /plantillas y otra con el mismo nombre en el directorio /plantillas/amp, se generará una versión amp de la página

#### /plantillas/includes ####

Directorio donde se almacenan los includes que se van a hacer desde otras plantillas

#### /plantillas/emails ####

Directorio donde se almacenan los htmls que se mandan por email desde los formularios 

#### /tracks ####

Directorio donde se almacenan los clicks que se hacen sobre enlaces

#### /xsl-stylesheets ####

Directorio donde se almacenan los estilos del sitemap.xml

### /administrador ###

Carpeta donde esta creado el administrador en Angular

