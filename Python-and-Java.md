<p align="center"><img src="https://github.com/dannylarrea/enunciados/blob/main/resources/phyton.png" width="40%"><img src="https://github.com/dannylarrea/enunciados/blob/main/resources/java.jpeg" width="40%"></p>


**Recursos:**

- Python Tutorial w3schools: https://www.w3schools.com/python/default.asp
  - https://colab.research.google.com/
  - VSC (extensión [Jupyter Keymap](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter-keymap), Jupyter)
  - https://www.kaggle.com/competitions
- Java Tutorial w3schools: https://www.w3schools.com/java/default.asp

**Exercicis:**

1. Donada una frase, comptar el nombre d’aparicions del caràcter a.
1. Donada una frase i un caràcter, comptar el nombre d’aparicions de la lletra demanada.
    ```
    // exemple de sortida
    Dame una frase: danny larrea
    Dame una letra: r
    r aparece 2 veces
    ```

1. Donada una frase, comptar el nombre de caràcters que hi apareixen des del principi.

1. Donada una frase, comptar el nombre de caràcters que hi apareixen a partir d'un caràcter donat.

1. Donada una frase, demanar a l’usuari un nombre (1 o 2) corresponent a una acció a realitzar:

   ```
   1. comptar el nombre de caràcters que hi apareixen des del principi.
   2. comptar el nombre de caràcters que hi apareixen a partir d'un caràcter donat.
   ```

   Si l'usuari introdueix un nombre diferent d'1 o 2 el programa ha de tornar a demanar un nombre fins que l'usuari introdueixi una de les dues opcions.

1. Donada una frase, comptar el nombre de vocals que hi apareixen.
1. Donada una frase, dir quina és la primera vocal que hi apareix.

1. Donada una sèrie d’enters acabada en 0, calcular la seva mitjana aritmètica.

1. Realitzar un algorisme que calculi els divisors d’un nombre donat.

1. Escriure un algorisme que determini si un nombre enter positiu és primer o no. Si no es enter positiu el programa tornarà a demanar el nombre.

1. Donada una frase, determinar si té més lletres b que c.

1. Donada una frase, comptar el nombre de paraules que comencen per a.

1. Donada una sèrie d’enters acabada en 0, decidir si un valor donat pertany o no a la seqüència.

1. Donada una frase, comptar el nombre de paraules. Una paraula està separada de les altres per un o més blancs.

1. Donada una frase, eliminar-ne els espais en blanc inútils. Un blanc no és necessari quan va davant d'un altre o bé es troba al principi o al final de la frase.


1. Mitjançant una frase donada, implementar un menú que permeti a l'usuari saber:

   **opció a**. quantes paraules de longitud mínima hi ha

   **opció b**. quina és la longitud mitjana de les paraules

   **opció c**. quin % de paraules que comencen en `a` tenen tres o més lletres

   **opció d**. quin % de paraules que tenen tres o més lletres comencen en `a`

   **opció e.** totes les paraules de longitud 3

...

----
### Objectiu 1. POO

**Pescamines (buscaminas)**

Volem implementar el joc del pescamines, basat en el clàssic joc inventat al 1989 per Robert Donner i que ha acompanyat al Windows entre les versions 3.1 i la 8.

Per simplificar ho implementarem en mode consola, amb un tauler quadrat de nxn cel·les, on s’amagaran nm mines. El funcionament del programa ha de ser el següent:

- Ens demanarà la mida n del tauler, un número d’1 a 26 (el tauler serà nxn). Ha de validar que la dada sigui correcta. Les files i columnes les numerarem amb lletres minúscules.
- Ens demanarà el nombre de mines nm d’1 a nxn. Ha de validar que la dada sigui correcta. Distribuirà aleatòriament les mines pel tauler.
- Ens anirà mostrant el tauler en l’estat actual i ens demanarà la cel·la a descobrir o a marcar/desmarcar com a mina, fins que descobrim totes les cel·les que no son mines o trobem una mina. Per indicar la cel·la farem servir la següent notació:
  - cf voldrà dir descobrir la cel·la cf (columna c, fila f)
  - cfm voldrà dir marcar o desmarcar com a mina la cel·la cf
- En mostrar el tauler a cada cel·la mostrarà:
  - Un '.' si no està descoberta i no està marcada com a mina
  - Un '*' si està marcada com a mina
  - Un número de 0 a 8 si està descoberta (i no és mina)
  - Un '#' si és mina i està descoberta
- Quan marquem una cel·la com a mina, si no estava marcada la marcarà, i si estava marcada la desmarcarà.
- Quan descobrim una cel·la:
  - Si és una mina s’acaba el joc.
  - Si no és mina i hi ha alguna mina a les cel·les dels costats (8 cel·les si no està a cap vora) mostrarà el nombre de mines que hi ha ales cel·les que l’envolta.
  - Si hi ha zero mines al voltant, mostrarà 0. Si una cel·la té 0 mines al voltant sabem que no hi ha cap mina al voltant, i tranquil·lament podríem descobrir les cel·les del seu voltant. Aquesta estratègia el nostre programa l’aplicarà de forma automàtica. Si alguna del costat torna a tenir 0 mines veïnes tornarà a repetir l’estratègia.
- Quan haguem descobert totes les cel·les sense mina s’acaba el joc.
- Un cop acabada la partida mostrarà el tauler totalment descobert i informarà si ha estat per ensopegar una mina o per haver-ho descobert tot.

El funcionament ha de ser similar als següents 2 jocs de proves:

<p align="center"><img src="https://github.com/dannylarrea/enunciados/blob/main/resources/ejemplo_buscaminas.png" width="60%"></p>

Es demana:

Fer el programa i les classes Casella i Tauler. Casella representarà cada una de les cel·les del
tauler del pescamines i Tauler serà una taula de Casella.

Per tal de fer-ho seguirem la següent estructura:

1. Crear la classe Casella amb els següents components:

   1. Atributs de la classe.

   1. Constructor: crea una casella amb 0 mines, que no descoberta, que no està marcada com a mina i que no és mina.

   1. Mètode getEsMina: torna si és una mina.

   1. Mètode setEsMina: posa una mina a la cel·la. Un cop posada una mina no es pot treure.

   1. Mètode getDescoberta: ens torna si està descoberta.

   1. Mètode setDescoberta: estableix que està descoberta. Un cop descoberta no es pot tornar a cobrir.

   1. Mètode getMinaMarcada: ens torna si està marcada com a mina pel jugador.

   1. Mètode setMarcaMina: si no està marcada com a mina la marca, i si ho està la desmarca.

   1. Mètode setMines: donat un valor estableix el nombre de mines de les cel·les veïnes.

   1. Mètode getMines: obté el valor del nombre de mines de les cel·les veïnes.

   1. Mètode toString: la representació gràfica d’una cel·la és '.' si no descoberta, '#' si és bomba, '*' i si està marcada com a mina i altrament el nombre de mines veïnes.

2. Crear la classe Tauler, en algun dels llenguatges que apareixen als criteris de correcció (eren c, c++ i java), amb els següents components:

   1. Atributs de la classe.

   1. Constructor: li pasem n i nm i crea un tauler amb nxn caselles, amb nm mines. Cada casella contindrà la informació del nombre de mines veïnes.

   1. Mètode posaMines: li pasem nm i posa les nm mines de forma aleatòria.

   1. Mètode comptaMines: per cada casella compta quantes mines té al voltant i estableix el
seu valor.

   1. Mètode hiHaMina: mira si hi ha mina en una casella a partir de les coordenades x,y.

   1. Mètode descobert: mira si el tauler està totalment descobert (si no hi ha cel·les sense
mines per descobrir) o no.

   1. Mètode descobreixCasella: descobreix una casella a partir de les coordenades x,y.

   1. Mètode descobreixTauler: destapa tot el tauler pel final del joc.

   1. Mètode descoberta: ens diu si una casella està descoberta o no a partir de les
coordenades x,y.
   1. Mètode marcaMina: a partir de les coordenades x,y marca una casella com a mina si no
estava marcada, i la desmarca si ja ho estava.
   1. Mètode minaMarcada: a partir de les coordenades x,y ens diu si la casella està marcada
com a mina.
   1. Mètode toString.

3. Crea el pseudocodi del programa principal.