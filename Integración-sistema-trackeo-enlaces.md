Para poder tener un trackeo de los enlaces, se debe incluir el siguiente código (el jquery se puede obviar si ya se ha incluido anteriormente)

```html
<script src="https://code.jquery.com/jquery-3.4.1.min.js"></script>
<script src="<?php $this->_asset('/js/cms-track.js'); ?>"></script>
```

Luego en los enlaces que se quieran seguir, solo es necesario añadirles la clase **btnTrack** y el atributo **data-track** con el nombre de seguimiento que queramos darle:

```html
<a href="http://www.ertomy.es" class="btnTrack" data-track="web-con-blank">ertomy.es</a>
```

Con esto se generará un fichero dentro de la carpeta **tracks** con el nombre que hayamos especificado en el atributo **data-track** donde incluirá la fecha de cuando ha sido pulsado.