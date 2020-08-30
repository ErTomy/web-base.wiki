El formulario de contacto se basa en el sistema de validación de formularios por lo que será necesario incluir el javascript de formularios (el de jquery se puede obviar si ya esta incluido)

```html
  <script src="https://code.jquery.com/jquery-3.4.1.min.js"></script>
  <script src="<?php $this->_asset('/js/cms-formularios.js'); ?>"></script>
```

Después debemos incluir el formulario de contacto de la siguiente forma:

```php
<!-- nombre del formulario, no se debe cambiar a no ser que se cambie en el fichero config\formularios.js -->
<?php $form = new Formulario('contacto'); ?>
<!-- iniciamos el formulario, pudiendo indicar clases de css que queramos añadirle -->
<?php $form->init('clase1 clase2'); ?> 
<!-- campos del formulario, deben especificar en el fichero config\formularios.js para poder validarlos -->
<fieldset> Nombre <input type="text" name="nombre"> </fieldset> 
<fieldset> Email <input type="text" name="email"></fieldset>
<fieldset> Opción <select name="opciones">
          <option value="">Seleccione una opción</option>  
          <option value="1">Uno</option>
          <option value="2">Dos</option>
          <option value="3">Tres</option>
        </select></fieldset>
<fieldset> Mensaje <textarea name="mensaje"></textarea></fieldset>
<fieldset> <input type="submit" value="Enviar"> </fieldset>
</form>
<!-- capa de confirmación de formulario enviado -->
<div id="<?php echo $form->divOK; ?>"></div>
```

Al completar el formulario se mandará un email con los parámetros indicados en el fichero **config\formularios.json** y la plantilla indicada que deberá estar alojada en la carpeta **plantillas\emails**