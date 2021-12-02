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

    <table>
        <tr>
            <th width="25%">Nombre</th>
            <th width="25%">Nacimiento</th>
            <th width="20%">Foto</th>
        </tr>
        <tr>
            <td>Spanky</td>
            <td>2010-11-03</td>
            <td><img src="https://github.com/dannylarrea/enunciados/blob/main/resources/paw-solid.svg" width="20%"></td>
        </tr>
        <tr>
            <td>Chelsy</td>
            <td>2019-09-04</td>
            <td><img src="https://github.com/dannylarrea/enunciados/blob/main/resources/paw-solid.svg" width="20%"></td>
        </tr>
        <tr>
            <td>Pizza dog</td>
            <td>2020-12-31</td>
            <td><center><img style="border-radius: 100%;" src="https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/129bb9da-6afa-4f1d-90b2-26cadf225e66/dctdwqr-2765230b-4382-4294-8be9-a8b373f97f09.png/v1/fill/w_1280,h_1280,strp/lucky_the_pizza_dog_by_hazel_dog_dctdwqr-fullview.png?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiJcL2ZcLzEyOWJiOWRhLTZhZmEtNGYxZC05MGIyLTI2Y2FkZjIyNWU2NlwvZGN0ZHdxci0yNzY1MjMwYi00MzgyLTQyOTQtOGJlOS1hOGIzNzNmOTdmMDkucG5nIiwiaGVpZ2h0IjoiPD0xMjgwIiwid2lkdGgiOiI8PTEyODAifV1dLCJhdWQiOlsidXJuOnNlcnZpY2U6aW1hZ2Uud2F0ZXJtYXJrIl0sIndtayI6eyJwYXRoIjoiXC93bVwvMTI5YmI5ZGEtNmFmYS00ZjFkLTkwYjItMjZjYWRmMjI1ZTY2XC9oYXplbC1kb2ctNC5wbmciLCJvcGFjaXR5Ijo5NSwicHJvcG9ydGlvbnMiOjAuNDUsImdyYXZpdHkiOiJjZW50ZXIifX0.MxPgQqyxd0nyIo-9KavOHkCuNFmBU0CNdvt11aMLd5E" width="20%"></center></td>
        </tr>
    </table>
1. Validar que los campos `name` y `birthday` del formulario "Añadir mascota" sean obligatorios utilizando javascript