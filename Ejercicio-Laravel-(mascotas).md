Temas:
- Migraciones
- Seeding
- **CR**U**D**
- File Uploads
- Estilos css:

  Para utilizar una hoja de estilos css esta se debe de ubicar dentro de la ruta `public/css/styles.css` y se debe de llamar desde el `fichero.blade.php` de la siguiente forma:
  ```html
  <link rel="stylesheet" type="text/css" href="{{asset('css/styles.css')}}">
  ```

Desarrollo (de manera individual):

1. Se ha de crear manualmente la base de datos `laravel_pets` y utilizar **migraciones** para generar la siguiente tabla: 

    **dogs**
    - id
    - name (VARCHAR 255)
    - birthday (DATE)
    - photo (VARCHAR 255) -> nullable

1. Generar un seeder de dog -> 25 registros: el campo `birthday` puede ser la misma fecha y el campo `photo` estar vacío

1. Rutas, vistas y lógica en controladores

   <p><img src="https://github.com/dannylarrea/enunciados/blob/main/resources/petsexercise_laravel.png" width="50%"></p>

Extras:

1. Si una mascota no tiene `photo` se ha de mostrar una imagen por defecto, por ejemplo:

    | Nombre | Nacimiento | Foto identificativa |
    | - | - | - |
    | Spanky  | 2010-11-03  | <img src="https://github.com/dannylarrea/enunciados/blob/main/resources/paw-solid.svg" width="10%"> |
    | Mishifu  | 2020-09-01  | <img src="https://github.com/dannylarrea/enunciados/blob/main/resources/paw-solid.svg" width="10%"> |
    | Pizza dog  | 2005-01-29  | <img src="https://images.chicmagazine.com.mx/lpiOAGHD9f7_Yam2tP24hn599fU=/958x596/uploads/media/2021/11/24/lucky-el-perro-pizza-foto.jpg" width="10%" height="10%"> |
    <table>
        <tr>
            <th width="25%">Nombre</th>
            <th width="25%">Nacimiento</th>
            <th width="20%">Foto</th>
        </tr>
        <tr>
            <td>Spanky</td>
            <td>2010-11-03</td>
            <td><img src="https://github.com/dannylarrea/enunciados/blob/main/resources/paw-solid.svg" width="10%"></td>
        </tr>
        <tr>
            <td>Chelsy</td>
            <td>2019-09-04</td>
            <td><img src="https://github.com/dannylarrea/enunciados/blob/main/resources/paw-solid.svg" width="10%"></td>
        </tr>
        <tr>
            <td>Pizza dog</td>
            <td>2020-12-31</td>
            <td><img style="border-radius: 100%;" src="https://images.chicmagazine.com.mx/lpiOAGHD9f7_Yam2tP24hn599fU=/958x596/uploads/media/2021/11/24/lucky-el-perro-pizza-foto.jpg" width="10%"></td>
        </tr>
    </table>
1. Validar que los campos `name` y `birthday` del formulario "Añadir mascota" sean obligatorios utilizando javascript