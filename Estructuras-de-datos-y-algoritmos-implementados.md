Como parte de la especificación del proyecto se requirió implementar listas enlazadas en sus diferentes variantes además de otras estructuras y algoritmos. Por la naturaleza dinámica de estas estructuras se emplean para almacenar información en el código que cambia constantemente. 
Listas implementadas: en el tablero, de forma global se toma cada casilla como un nodo de alguna lista, puede ser simple, doblemente enlazada o circular, dependiendo del camino que se asigne al jugador.

***

El nodo casilla está adaptado a la Tablero con el constructor ``Casilla (String tipoCasilla, int coordenadaCasillaX, int coordenadaCasillaY)`` que garantiza la movilidad del jugador durante el juego. Además de incorporar los métodos ``crearCasilla(String tipoCasilla), crearEstrella(), ponerEstrella(), eliminarEstrella()``. 

Listas simples: hay una en el Tablero compuesta por un subcamino de casillas azules neutras con una morada en medio. El subcamino azul se crea como lista en el método ``agregarSubCaminoDos()`` que toma como último nodo a la casilla verde número 12 y le añade los siguientes nodos continuamente sobre las posiciones en X y Y, incluyendo la casilla morada de teletransporte. 

Lista Circular: el método ``agregarCaminoPrincipal()`` establece una lista circular que posee casillas azules, rojas y verdes, la cual termina una vez que se acaban las rondas indicadas por los participantes al Inicio. El jugador puede recorrer la lista con uno de sus métodos llamado ``moverJugador(int numeroDados)``, que maneja los atributos booleanos ``direccionAuxiliar, direccionInversa y direccionTeletransport``e encargados de controlar a qué casilla debe dirigirse el jugador de acuerdo con el ``numeroDados``. Para este caso específico, la lista circular se recorre cuando se valida que la casilla azul sea la siguiente y que todos los atributos sean false.

Lista doblemente enlazada: en el tablero se construyó 3 listas doblemente enlazadas. Dos como nexos en el camino principal y una de forma externa.
Las dos anexadas al camino principal se implementan en el Tablero con los métodos ``agregarSubCaminoUno()`` y ``agregarSubCaminoTres()`` . Estos se ingresan desde las casillas verdes o rojas, así que al caer en cualquiera de esas el atributo direccionAuxiliar se vuelve true para que el siguiente movimiento de este jugador sea en casillas amarillas. El movimiento del jugador según el método ``moverJugador(int numeroDados)`` determinará si continua en la lista o si se pasa a la lista circular del camino principal.

La tercera lista doblemente enlazada se trabaja con el método ``agregarSubCaminoCuatro()`` en el Tablero. En esta lista el jugador se desplaza hasta llegar al final de las siete casillas amarillas, si el número en los dados excede el numero de casillas restantes, se desplaza hasta el final y retrocede la cantidad faltante, para controlar este movimiento se utiliza el método del jugador ``moverJugador(int numeroDados) ``.

Arreglos: en la clase Partida se trabaja con el arreglo de jugadores declarado como:
``Jugador listaJugadores[] = new Jugador[Inicio.cantidadJugadores]``, el cual se emplea en diversas clases a lo largo del proyecto. Una de esas clases es la clase padre Minijuego. Este arreglo es manejado mediante el método ``ordenarResultados()`` donde se utiliza el algoritmo de Selection Sort para ordenar la lista de jugadores con sus respectivos resultados en orden descendente y de esta manera desplegar en pantalla las monedas adquiridas por cada jugador al final de cada minijuego. De manera similar se vuelve a utilizar en la clase Final, donde se muestran los resultados finales que dejó la partida, esta vez el Selection Sort ordena los puntos totales obtenidos por cada jugador de mayor a menor y así determinar el vencedor (es) en dicha partida.

Pila: 
Los métodos ``push()``, ``pop()`` y ``seek()`` de esta estructura se aprovecharon para crear la baraja de eventos solicitada. Se interpreta a cada Evento instanciado como item de la pila y aplicado a dicha instancia los métodos se programan de la siguiente manera:

``-public void push(int tipo) {``
``        Evento newEvent = new Evento(tipo);``
``	newEvent.next=this.eventoHead; eventoHead= newEvent;``
`` }``

``public void pop() {eventoHead= eventoHead.next;}``

``-public void seek(Jugador jugadorActual, Jugador[] listaJugadores, Tablero tablero) {`` 

``eventoHead.ejecutarEvento(jugadorActual, listaJugadores, tablero); }``

Gracias a estos métodos y al método ``barajarArray (int[] array)`` se puede cumplir que, al barajar los números del array asociados a un tipo de evento y su frecuencia se vaya avanzando a través de la pila por medio de`` peek()`` que ejecuta la selección del evento y ``pop()`` que la pila siga su curso hacia el próximo evento, esto sin restarle importancia a ``push() `` que se encarga de agregar los 9 distintos tipos de eventos a la pila.
