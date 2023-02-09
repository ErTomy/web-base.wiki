#### Instalación ####

Para integrar el CMS para un nuevo proyecto lo primero sera descargar el repositorio en formato zip o clonar el proyecto con GIT

![imagen](https://user-images.githubusercontent.com/8307389/217859212-905d0517-15a8-4273-b810-978b1b1a2b97.png)

Una vez descargado editaremos el fichero **./config.php** para establecer las variables generales del proyecto:

![imagen](https://user-images.githubusercontent.com/8307389/217860102-42d21c8e-0441-4a5c-8d2c-c470741bc259.png)

Una vez establecidas debemos asegurarnos de dar permisos de lectura y escritura al usuario web sobre los ficheros de la **/config** y a los directorios **/comentarios ** y **tracks**

Con esto ya podremos acceder al administrador con el usuario y contraseña que hayamos establecido en el fichero **./config.php** accediendo a la ruta (cambiar localhost por la url donde vaya a estar):

http://localhost/administrador

Tendremos los siguientes apartados en el menú de administración:

#### Páginas ####

Desde aquí podremos administrar las páginas del CMS, para ello nos aparecerá un listado de las páginas con su ruta (debe empezar siempre con / ) y la plantilla que se usa. Si modificamos o añadimos una nueva nos aparecerá una ventana emergente con las siguientes opciones:

![imagen](https://user-images.githubusercontent.com/8307389/217865121-44ccf3ad-849b-4eba-820a-3493de469430.png)

* Ruta: la ruta de la página (evitar símbolos, espacios )
* Plantilla: desplegable con las plantillas disponibles en el directorio /plantillas
* Sitemap priority: prioridad que se le dará a la página en el sitemap.xml
* Sitemap frequency: frecuencia que se le dará a la página en el sitemap.xml

A parte podemos definir parámetros, que son variables locales de la página. Si añadimos una variable, le asignamos un nombre y su valor con lo que en la plantilla podremos mostrarla de la siguiente forma:

`<?php echo $this->parametro; ?>`








#### Redirecciones ####
#### Variables ####
#### Comentarios ####
#### Estadísticas enlaces ####


