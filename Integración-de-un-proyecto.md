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

A parte podemos definir parámetros, que son variables locales de la página. Si añadimos una variable, le asignamos un nombre y su valor con lo que en la plantilla podremos mostrarla de la siguiente forma (usamos el ejemplo del parámetro de la imagen de arriba):

`<?php echo $this->parametro; ?>`

#### Redirecciones ####

Sirve para realizar redirecciones "HTTP/1.1 301 Moved Permanently" , para ello nos aparece un listado de las rutas antiguas y a donde deben redirigir

#### Variables ####

Existe la posibilidad de definir variables generales para toda la web, para ellos las definiremos en este apartado y luego desde cualquier plantilla podremos obtener su valor con el siguiente código:

` <?php echo $this->__var('nombre_de_la_variable'); ?>`

#### Comentarios ####

Si tenemos integrado el sistema de comentarios en las páginas, aquí nos aparecerá un listado de todas las páginas con el total de comentarios y el numero de comentarios pendientes de validar para que se muestren en la web. Una vez seleccionada la página nos aparecerá u listado de los comentarios pudiendo modificarlos para su publicación:

![imagen](https://user-images.githubusercontent.com/8307389/217868499-16b91ae4-7f78-47f5-974c-ac490a09bc52.png)

#### Estadísticas enlaces ####

Por ultimo tendremos las estadísticas de los enlaces en los que tengamos activado el trackeo, pudiendo filtrar por año y mes

