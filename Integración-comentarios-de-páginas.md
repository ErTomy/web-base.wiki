Los comentarios de las páginas se basan en el sistema de validación de formularios por lo que será necesario incluir el javascript de formularios (el de jquery se puede obviar si ya esta incluido)

```html
  <script src="https://code.jquery.com/jquery-3.4.1.min.js"></script>
  <script src="<?php $this->_asset('/js/cms-formularios.js'); ?>"></script>
```

Después debemos incluir el formulario de inserción de comentarios de la siguiente forma:

```php
<!-- nombre del formulario, no se debe cambiar a no ser que se cambie en el fichero config/formularios.js -->
<?php $form = new Formulario('comentario'); ?>
<!-- iniciamos el formulario, pudiendo indicar clases de css que queramos añadirle -->
<?php $form->init('clase1 clase2'); ?> 
<!-- campos del formulario, hay que mantener los nombres -->
<fieldset> Nombre <input type="text" name="nombre"> </fieldset> 
<fieldset> Email <input type="text" name="email"></fieldset>
<fieldset> Comentario <textarea name="comentario"></textarea></fieldset>
<fieldset> <input type="submit" value="Enviar"> </fieldset>
</form>
<!-- capa de confirmación de formulario enviado -->
<div id="<?php echo $form->divOK; ?>"></div>
```

Después para poder mostrar los comentarios validados se incluiría el siguiente código en la plantilla:

```php
<?php $comentarios = $form->comentarios(); ?>
Número de comentarios: <?php echo count($comentarios); ?>
<ul>
  <?php foreach($comentarios as $key=>$comentario){ ?>
    <li>
      <label> Fecha:</label> <?php echo $comentario->date; ?> </fieldset> <br>
      <label> Nombre:</label> <?php echo $comentario->nombre; ?> </fieldset> <br>
      <label> Email:</label> <?php echo $comentario->email; ?> </fieldset> <br>
      <label> Comentario:</label> <?php echo $comentario->comentario; ?> </fieldset> 
    </li>
  <?php } ?>
</ul>
```

Al insertar un formulario se genera un fichero json en la carpeta **comentarios** con el nombre de la ruta de la página y el parámetro **validate** a false para que no se muestre directamente en el listado de la página. Se deberá acceder al administrador para gestionar los comentarios.
