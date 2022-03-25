**Recursos:**

- Python Tutorial w3schools:
  - https://www.w3schools.com/python/default.asp
  - https://colab.research.google.com/
  - VSC (extensión [Jupyter Keymap](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter-keymap), Jupyter)
  - https://www.kaggle.com/competitions

**Exercicis:**

1. Donada una frase, comptar el nombre d’aparicions del caràcter a.

2. Donada una frase i un caràcter, comptar el nombre d’aparicions de la lletra demanada.
    ```
    // exemple de sortida
    Dame una frase: danny larrea
    Dame una letra: r
    r aparece 2 veces
    ```

3. Donada una frase, comptar el nombre de caràcters que hi apareixen des del principi.

4. Donada una frase, comptar el nombre de caràcters que hi apareixen a partir d'un caràcter donat.

5. Donada una frase, demanar a l’usuari un nombre (1 o 2) corresponent a una acció a realitzar:

   ```
   1. comptar el nombre de caràcters que hi apareixen des del principi.
   2. comptar el nombre de caràcters que hi apareixen a partir d'un caràcter donat.
   ```

   Si l'usuari introdueix un nombre diferent d'1 o 2 el programa ha de tornar a demanar un nombre fins que l'usuari introdueixi una de les dues opcions.

6. Donada una frase, comptar el nombre de vocals que hi apareixen.

6. Donada una frase, dir quina és la primera vocal que hi apareix.

8. Donada una sèrie d’enters acabada en 0, calcular la seva mitjana aritmètica.

9. Realitzar un algorisme que calculi els divisors d’un nombre donat.

10. Escriure un algorisme que determini si un nombre enter positiu és primer o no. Si no es enter positiu el programa tornarà a demanar el nombre.

----

- **test 1:** 
  Donada una frase i una posició comptar el nombre de vocals que hi apareixen a partir de la posició donada (la posició donada no està inclosa). Si la posició no existeix, s'ha de demanar una altra posició fins que la posició existeixi.

    ```
    Dame una frase:
    Esta es la frase de ejemplo

    Dame una posición:
    5

    Hay 8 vocales
    ```

    ```
    Dame una frase:
    Esta es la frase de ejemplo

    Dame una posición:
    35

    No existe, dame otra posición:
    7

    Hay 7 vocales
    ```
----

11. Donada una frase, determinar si té més lletres b que c.

12. Donada una frase, comptar el nombre de paraules que comencen per a.

13. Donada una sèrie d’enters acabada en 0, decidir si un valor donat pertany o no a la seqüència.

14. Donada una frase, comptar el nombre de paraules. Una paraula està separada de les altres per un o més blancs.

15. Donada una frase, eliminar-ne els espais en blanc inútils. Un blanc no és necessari quan va davant d'un altre o bé es troba al principi o al final de la frase.


16. Mitjançant una frase donada, implementar un menú que permeti a l'usuari saber:

    **opció a**. quantes paraules de longitud mínima hi ha

    **opció b**. quina és la longitud mitjana de les paraules

    **opció c**. quin % de paraules que comencen en `a` tenen tres o més lletres

    **opció d**. quin % de paraules que tenen tres o més lletres comencen en `a`

    **opció e.** totes les paraules de longitud 3


17. Direm que un nombre és irreal si totes les seves xifres estan en ordre ascendent. Dissenyeu una funció que comprovi si un nombre N és irreal.

18. Donada una xifra entera, representar-la en nombres romans.

**[Funcions](https://www.w3schools.com/python/python_functions.asp)**

19. Fer l'exercici 17 utilitzant una funció anomenada `irreal`

20. Fer l'exercici 18 utilitzant una funció anomenada `numRoma`

21. Escriure una funció que transformi un nombre decimal en binari i una altra que transformi un nombre binari en decimal, les funcions han de retornar un nombre. L’aplicació demanarà un nombre (decimal o binari) i mostrarà un menú amb les dues opcions.

**[Classes and Objects](https://www.w3schools.com/python/python_classes.asp)**

22. Realitzar [el problema 153](https://www.aceptaelreto.com/problem/statement.php?id=153) mitjançant una funció anomenada horaReal que tingui com a variable d'entrada una hora llegida.

23. A partir del següent codi:

    ```python
    class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def hello(self):
        print("Hello my name is " + self.name)

    p1 = Person("John", 36)
    p1.hello()

    ```

    Afegir l’atribut `dni` a la classe `Person` i dues funcions `identify` i `born` que mostri per pantalla `My identification is *dni*` i `I was given life in this world on *data*` respectivament. Fer els canvis respectius al constructor.

24. Fes una classe anomenada `Password` tal que:
    - Tingui els atributs `longitud` i `contrasenya`. Per defecte, la longitud serà de 8.
    - Els constructors seran els següents:
       - Un constructor amb el password que nosaltres li passem. Aquest constructor assignarà la longitud pertinent.
       - Un constructor amb la longitud que nosaltres li passem. Aquest constructor generarà una contrasenya aleatòria amb aquesta longitud.
    - Tingui els mètodes:
       - `esFort()`: retorna un booleà si és fort o no, perquè sigui fort ha de tenir almenys 2 majúscules, almenys 1 minúscula i com a mínim 5 nombres.
       - `generarPassword()`: genera la contrasenya de l'objecte amb la longitud que tingui.
       - Mètode `get` per a contrasenya i longitud.
       - Mètode `set` per a longitud.
    
    Afegeix tot el necessari per testejar la classe 'Password': crea passwords en bucle, amb i sense mida específica, i guarda'ls dintre d'un array, per últim itera l'array i mostra si les contrasenyes generades o introduïdes són fortes o no.


25. **La Ruleta Rusa**

    Los jugadores han de utilizar un revolver con un sola bala en el tambor. Las clases a hacer son:

    **Pistola**:
    - Atributos:
        - posición actual (posición del tambor donde se lanza el disparo)
        - posición bala (la posición del tambor donde se encuentra la bala)
    
      **Indicación:** Estas dos posiciones, se generarán aleatoriamente (los valores pueden ser del 1 al 6).

    - Funciones:
        - `disparar()`: compara la posición actual con la posición de la bala, devuelve `True` si la bala coincide con la posición actual o `False` en caso contrario. Después de comprobar la posición y antes de devolver `True` o `False` ha de llamar a la función siguienteBala().
        - `siguienteBala()`: cambia a la siguiente posición del tambor (si la posición actual es 6 cambiará a 1)
        - `toString()`: muestra información del revolver (posición actual y donde está la bala)


    **Clase Pistola**:
    ```python
    # coding=utf-8
    import random

    class Pistola:
        def __init__(self):
            self.posActual = random.randint(1, 6)
            self.posBala = random.randint(1, 6)

        def disparar(self):
            if self.posActual==self.posBala:
                self.siguienteBala()
                return True
            else:
                self.siguienteBala()
                return False

        def siguienteBala(self):
            if self.posActual==6:
                self.posActual=1
            else:
                self.posActual=self.posActual+1
        
        def toString(self):
            print("Posición actual: " +str(self.posActual))
            print("Posición bala: " +str(self.posBala))
    ```    
    **Jugador:**
    - Atributos:
        - id (representa el número del jugador, empieza en 1)
        - nombre (atributo opcional)
        - vivo (indica si el jugador está vivo o no!)
    - Funciones:
        - `disparar(pistola)`: el jugador se apunta y se dispara, si la bala se dispara, el jugador muere.
    
    **Juego:**
    - Atributos:
        - Jugadores (este atributo es una lista de objetos)
        - Pistola (este atributo es un objeto)
    - Funciones:
        - `finJuego()`: cuando un jugador muere, devuelve `true`
        - `ronda()`: cada jugador se apunta y se dispara, si después del disparo sigue vivo se mostrará `"El jugador **** NO ha muerto en esa ronda."`, si muere se mostrará `"El jugador **** ha muerto en esa ronda."`. Cuando acabe de mostrar el estado de cada jugador mostrará el estado de la partida llamando a la función finJuego().

            ```
            // Ejemplo 1:
            Número de jugadores: 3
            Introduce el nombre del jugador: danny
            Introduce el nombre del jugador: xavi
            Introduce el nombre del jugador: diego
            Posición actual: 3
            Posición bala: 3
            El jugador se dispara. 
            El jugador danny ha muerto en esa ronda.
            Posición actual: 4
            Posición bala: 3
            El jugador se dispara. 
            El jugador xavi no ha muerto en esa ronda.
            Posición actual: 5
            Posición bala: 3
            El jugador se dispara. 
            El jugador diego no ha muerto en esa ronda.
            -> Estado de la partida: el juego ha acabado... 


            // Ejemplo 2:
            Número de jugadores: 2
            Introduce el nombre del jugador: miguel
            Introduce el nombre del jugador: david
            Posición actual: 1
            Posición bala: 2
            El jugador se dispara. 
            El jugador miguel no ha muerto en esa ronda.
            Posición actual: 2
            Posición bala: 2
            El jugador se dispara. 
            El jugador david ha muerto en esa ronda.
            -> Estado de la partida: el juego ha acabado... 

            // Ejemplo 3:
            Número de jugadores: 1
            Introduce el nombre del jugador: laura
            Posición actual: 2
            Posición bala: 5
            El jugador se dispara. 
            El jugador laura no ha muerto en esa ronda.
            -> Estado de la partida: el juego NO ha acabado!
            ```

    **Indicaciones:**
    - El número de jugadores será decidido por el usuario, pero debe ser entre 1 y 6. Si no está en este rango, por defecto será 6.

    - En cada turno uno de los jugadores, dispara el revólver, si este tiene la bala el jugador muere. Al final de la ronda se mostrará el estado de la partida.

    - Aunque no se haya comentado, recuerda hacer todo lo necesario para probar el programa.

26. [Pescamina (buscamina)](https://drive.google.com/file/d/1YtwRfhrdkxwrLDSeZggWy_XhGi14XHvw/view?usp=sharing)