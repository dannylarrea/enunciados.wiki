**Fichero vista:**

- Obligatoriamente ha de tener el token `@csrf` y el enlace al fichero javascript `ajax.js`:
  ```html
  <meta name="csrf-token" id="token" content="{{ csrf_token() }}">
  <script src="js/ajax.js"></script>
  ```

- En lugar de utilizar ~`{{method_field('METHOD')}}`~ se ha de utilizar: 
  ```html
  <input type="hidden" name="_method" value="METHOD" id="...">
  ```

**ajax.js**
```JS
function objetoAjax() {
    var xmlhttp = false;
    try {
        xmlhttp = new ActiveXObject("Msxml2.XMLHTTP");
    } catch (e) {
        try {
            xmlhttp = new ActiveXObject("Microsoft.XMLHTTP");
        } catch (E) {
            xmlhttp = false;
        }
    }
    if (!xmlhttp && typeof XMLHttpRequest != 'undefined') {
        xmlhttp = new XMLHttpRequest();
    }
    return xmlhttp;
}

/* Función implementada con AJAX */
function name(params) {
    /* Si hace falta obtenemos el elemento HTML donde introduciremos la recarga (datos o mensajes) */
    /* Usar el objeto FormData para guardar los parámetros que se enviarán:
       formData.append('clave', valor);
       valor = elemento/s que se pasarán como parámetros: token, method, inputs... */
    var formData = new FormData();
    formData.append('_token', document.getElementById('token').getAttribute("content"));


    /* Inicializar un objeto AJAX */
    var ajax = objetoAjax();

    ajax.open("POST", "ruta", true);
    ajax.onreadystatechange = function() {
        if (ajax.readyState == 4 && ajax.status == 200) {
            var respuesta = JSON.parse(this.responseText);
            /* Leerá la respuesta que es devuelta por el controlador: */

        }
    }

    ajax.send(formData);
}
```

**ObjetoController.php**

Ha de devover un JSON
```php
return response()->json(array('resultado'=> 'OK'));
return response()->json(array('resultado'=> 'NOK: '.$th->getMessage()));
return response()->json($datos);
```