**Recuerda:** hay dos maneras de obtener un repositorio de GitHub:

   - puedes crear uno tu mismo:
     - añadiendo README file :white_check_mark:
     - o sincronizando un directorio de tu ordenador personal con un repositorio sin inicializar de GitHub (sin añadir README file)
   - puedes trabajar como colaborador en el repositorio de alguien más y contribuir a este


**Ejercicio 1:**

Digamos que tienes una carpeta en tu computadora donde se encuentra tu código y quieres ponerlo en GitHub para poder usar control de versiones de manera remota.

  > Descomprime el archivo [pokedex.zip](https://drive.google.com/file/d/1yqhBFwx-kYLqWM-rI-yr0fcIYwXAG8EX/view?usp=sharing) en tu ordenador local y sincroniza el directorio **pokedex-main** (directorio que contiene el proyecto web) con un repositorio sin inicializar de GitHub llamado pokedex. Utiliza _GitHub Pages_ para publicar el contenido del repositorio en la web.


**Ejercicio 2:**

Siguiendo el flujo de trabajo colaborativo que hemos visto en clases...

---

> :arrows_counterclockwise: Flujo de trabajo colaborativo

> ![flujoColaborativo](https://github.com/dannylarrea/enunciados/blob/main/resources/flujo%20colaborativo%20GitGitHub.drawio.svg)

> > Ejemplo de flujo con 2 desarrolladores: **A** y **B**

> > (1) en local cada desarrollador clona el repositorio de GitHub que se utilizará para el proyecto

> > (2) en local cada desarrollador crea una nueva rama: `dev1`, `dev2`

> > (3) después de desarrollar **A** quiere subir una versión estable de su tarea: sube los nuevos commits de su rama local `dev1` a GitHub

> > (4) en GitHub se crea un **Pull Requests** para fusionar el contenido de una rama en otra: `dev1 -> main`

> > (5) en GitHub se elimina la rama de desarrollo utilizada (~~`dev1`~~)

> > (6) en local cada desarrollador actualiza la rama `main` con el contenido remoto

> > (7) en local **A** elimina la rama de desarrollo (~~`dev1`~~)

> > (8) en local **B** fusiona su rama de desarrollo con el contenido actualizado de `main`: `main -> dev2`

> > **Volver a repetir el proceso**

> > (2) en local **A** crea una nueva rama de desarrollo...

----

Busca una pareja y escoge quién será el programador 1 y el programador 2. **Programador 1** desarrollará el front-end de la aplicación (html y css) mientras que **programador 2** desarrollará la estructura de ficheros y directorios y el back-end de la aplicación (js).

1. **[Regla de protección de rama](https://docs.github.com/es/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/managing-a-branch-protection-rule)**

   En la rama `main` usa una regla de protección, ha de tener la siguiente configuración:

   * Requerir que las ramas estén actualizadas antes de fusionarlas

2. El orden de despliegue en GitHub será:

   1. estructura de ficheros y directorios

   2. front-end

   3. back-end

   Se revisará que el despliegue siga el orden indicado.

3. Desarrollo:

    * estructura de ficheros y directorios:
        ```
        jokes
            - css/
                style.css
            - js/
                code.js
            - index.html
        ```

    * `index.html`:

        ```HTML
        <!DOCTYPE html>
        <html lang="en">

        <head>
            <meta charset="UTF-8">
            <meta http-equiv="X-UA-Compatible" content="IE=edge">
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <link rel="stylesheet" href="css/style.css">
            <title>Jokes</title>
            <script src="js/code.js"></script>
        </head>

        <body>
            <h2 id="joke">Presione el botón de abajo</h2>
            <button onclick="getJoke()">Cuéntame un chiste</button>
        </body>

        </html>
        ```
    * `style.css`:
        ```CSS
        body {
            background-color: black;
            margin: 0;
        }

        h2 {
            font-family: Playfair Display, sans-serif;
            font-weight: bold;
            font-size: 18px;
            line-height: 24px;
            text-align: center;
            color: #FFFFFF;
        }

        button {
            background: #2694FA;
            box-shadow: 0px 4px 12px rgba(47, 155, 255, 0.1);
            border-radius: 8px;
            font-family: Roboto, Arial;
            font-size: 14px;
            line-height: 16px;
            color: #FFFFFF;
            border: none;
            padding: 6px 24px;
            display: block;
            margin-left: auto;
            margin-right: auto;
            margin-top: pointer;
            transition: 250ms ease;
        }

        button:hover {
            background: #0073DE;
            box-shadow: 0px 4px 12px rgba(47, 255, 186, 0.1);
        }

        button:active {
            transform: scale(.85);
        }
        ```

    * `code.js` :
        ```JS
        //A, B, C,..,G deben de ser chistes
        const jokes = ["A", "B", "C", "D", "E", "F", "G"];

        function getJoke() {
            document.getElementById("joke").innerHTML = '"' + jokes[parseInt(Math.random() * jokes.length)] + '"';
        }
        ```

4. Utiliza **GitHub Pages** para publicar el contenido del repositorio en la web.

**Ejercicio 3:**

Siguiendo el flujo de trabajo colaborativo que hemos visto en clases...

---

> :arrows_counterclockwise: Flujo de trabajo colaborativo

> ![flujoColaborativo](https://github.com/dannylarrea/enunciados/blob/main/resources/flujo%20colaborativo%20GitGitHub.drawio.svg)

> > Ejemplo de flujo con 2 desarrolladores: **A** y **B**

> > (1) en local cada desarrollador clona el repositorio de GitHub que se utilizará para el proyecto

> > (2) en local cada desarrollador crea una nueva rama: `dev1`, `dev2`

> > (3) después de desarrollar **A** quiere subir una versión estable de su tarea: sube los nuevos commits de su rama local `dev1` a GitHub

> > (4) en GitHub se crea un **Pull Requests** para fusionar el contenido de una rama en otra: `dev1 -> main`

> > (5) en GitHub se elimina la rama de desarrollo utilizada (~~`dev1`~~)

> > (6) en local cada desarrollador actualiza la rama `main` con el contenido remoto

> > (7) en local **A** elimina la rama de desarrollo (~~`dev1`~~)

> > (8) en local **B** fusiona su rama de desarrollo con el contenido actualizado de `main`: `main -> dev2`

> > **Volver a repetir el proceso**

> > (2) en local **A** crea una nueva rama de desarrollo...

----

Busca una pareja distinta a la del ejercicio anterior y escoge quién será el programador 1 y el programador 2. **Programador 2** desarrollará el front-end de la aplicación (html y css) mientras que **programador 1** desarrollará la estructura de ficheros y directorios y el back-end de la aplicación (js).

1. **[Regla de protección de rama](https://docs.github.com/es/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/managing-a-branch-protection-rule)**

   En la rama `main` usa una regla de protección, ha de tener la siguiente configuración:

   * Requerir revisiones de solicitudes de cambios antes de fusionar
   * Revisiones de aprobación requeridas: 2

2. El orden de despliegue en GitHub será:

   1. estructura de ficheros y directorios

   2. front-end

   3. back-end

   Se revisará que el despliegue siga el orden indicado. Utiliza _GitHub Pages_ para publicar el contenido del repositorio en la web.

3. Desarrollo:

    * estructura de ficheros y directorios:
        ```
        modal-box
            - css/
                style.css
            - js/
                code.js
            - index.html
        ```

    * La aplicación a desarrollar debe de ser una de las que aparecen en la siguiente lista:

        * [Modal Box 1](https://www.w3schools.com/howto/tryit.asp?filename=tryhow_css_modal)

        * [Modal Box 2](https://www.w3schools.com/howto/tryit.asp?filename=tryhow_css_modal2)

        * [Modal Box 3](https://www.w3schools.com/howto/tryit.asp?filename=tryhow_css_modal_bottom)

4. Utiliza **GitHub Pages** para publicar el contenido del repositorio en la web.
