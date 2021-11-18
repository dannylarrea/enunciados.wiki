Estilos y lógica que se utilizarán en el desarrollo de la app:
- CSS - Horizontal Scroll Menu
- Google font
- Flex
- Clic pokeball
- `galleryRandom()` randomizar imagenes en la galería


**Para cada ejercicio es necesario utilizar un documento html correctamente ligado a una hoja de js.**

**Ejercicio 1.** Utilizar `window.onload = function() { //code...}` para mostrar un alert con el mensaje "hello world".

> Enlace de referencia:
>  - https://developer.mozilla.org/es/docs/Web/API/GlobalEventHandlers/onload

**Ejercicio 2.** Crear una función `saludo` tal que, dependiendo de la hora actual, realize los siguientes cambios en el documento html:

  - obtenga un elemento h1 con id "saludo" y muestre dentro de él la frase ¡Buenos días! o ¡Buenas noches! y
  - cambie el color de fondo del documento html (obtener el elemento body) a rgb(238, 107, 47) (de día) y #3E3730 (de noche).

Definiremos día y noche si se cumple la siguiente condición de hora:
```js
if(hora < 7 || hora > 17){ // podéis cambiar el número de hora (7, 17, etc) en el condicional del if para realizar pruebas
    //noche
}else{
    //día
}
```
Para comprobar el funcionamiento de la función creada se ha de llamar a esta utilizando:
```js
window.onload = function() {
    saludo();
}
```
> Enlaces de referencias:
>   - https://www.w3schools.com/js/js_dates.asp
>   - https://www.w3schools.com/js/js_date_methods.asp
>   - https://www.w3schools.com/jsref/prop_style_backgroundcolor.asp

**Ejercicio 3.** Crear una función `getListRandom` que admita tres variables `(n, min, max)` y **retorne** una lista (array) de números aleatorios no repetidos. La función llamará a la función `getRndInteger(min, max)` para obtener números aleatorios entre el mínimo y el máximo indicados (incluidos ambos) y utilizará estos números para crear la lista que ha de devolver.
```JS
// This JavaScript function always returns a random number between min and max (both included):
function getRndInteger(min, max) {
  return Math.floor(Math.random() * (max - min + 1) ) + min;
}
```

Para comprobar el funcionamiento de la función creada se ha de llamar a esta utilizando:
```js
window.onload = function() {
    console.log(getListRandom(10, 1, 10));
}
// ejemplo de console.log devuelto:
[10, 1, 7, 8, 9, 3, 6, 5, 4, 2]
// ejemplo de console.log devuelto:
[5, 1, 9, 7, 4, 10, 2, 8, 6, 3]
// ejemplo de console.log devuelto:
[2, 10, 9, 6, 4, 1, 3, 8, 5, 7]
```
> Enlace de referencia:
>   - https://www.w3schools.com/js/js_random.asp

**Ejercicio 4.** Crear una función `buttonOpacity` que realize los siguientes cambios en el documento html:

  - obtenga una imagen y cambie su opacidad (propiedad css `opacity`) a `0.5` o `1`.

La función ha de implementar un condicional que permita comprobar si la opacidad es igual a `0.5`, si lo es cambia la opacidad a `1`, en cualquier otro caso la cambia a `0.5`.

Para comprobar el funcionamiento de la función creada se ha de utilizar el evento `onclic` en una imagen añadida al documento html (p. ej. la pokeball).

> Enlace de referencia:
>   - https://www.w3schools.com/jsref/prop_style_opacity.asp