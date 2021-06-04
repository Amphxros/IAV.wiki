## P4: Dune

Proyecto realizado por el grupo 10 de la asignatura de IAV del año 2020/2021 compuesto por:
|Amparo Rubio Bellón | Marcos Llinares Montes | Alejandro Plázer Arnaz | Liyuan Li |Jorge Zurdo Izquierdo|
|--|--|--|--|--|

**Version de Unity: 2020.1.4**
[Enlace al repositorio](https://github.com/amprubio/IAV-G10)

Este proyecto muestra la implementación de una IA que funcione como controlador automático de un ejército en el juego de estrategia en tiempo real Dune, capaz de tomar decisiones sobre qué órdenes dar a sus unidades e instalaciones.
## Introduccion
![imagen](https://user-images.githubusercontent.com/37513637/120363968-002ef280-c30d-11eb-8d06-dd7f05e39338.png)

# El controlador automático
El controlador automático está implementado de la siguiente manera:
* Utilizando un Enum de posibles objetivos, controla las posiciones a las que puede ordenar a sus unidades que se muevan, sean objetivos enemigos, aliados o neutros.
* Utilizando un Enum de posibles movimientos, controla qué unidades, y cuántas de estas moverá en un determinado momento.
* Utilizando listas para almacenar la información de cuántas unidades o edificios posee, y cuántas unidades o edificios posee el enemigo, determina si moverá o construirá unidades.
* Posee una interfaz simple que indica la cantidad de dinero que tiene el controlador en un determinado momento.

**Think**
Aquí el controlador, si se trata del primer paso (0), iniciará las partes básicas de sus componentes, incluyendo su mapa de influencia (?). Caso contrario, obtendrá la información del campo de batalla, conociendo cuantos edificos y unidades tienen tanto el controlador mismo como su oponente, y determinará que hacer en base a su estado:

* Si tiene instalaciones base, procederá a determinar si tiene dinero suficiente para construir alguna unidad. De ser así, se encargará de construir unidades (dando prioridad a los extractores, luego exploradores, finalmente destructores), y luego ejecutará sus movimientos; caso contrario, de no tener dinero, procederá a mover las unidades que tenga, a menos que no tenga unidades, en cuyo caso no podrá hacer nada.
* Si determina que sus bases han sido destruidas, o alternativamente, que las bases enemigas han sido destruidas, se desactivará el controlador.

**Crear Unidades**
Aquí el controlador revisa si tiene el dinero suficiente, y el número de unidades de este tipo no excede el límite, procederá a construir la unidad. Si se trata de un extractor, adicionalmente, lo mandará a la zona de recursos limitados más cercana.

**Mover Unidades**
Aquí mueve a las unidades utilizando tres parámetro para cada una de ellas:
* Mover la última unidad de este tipo construida
* Mover todas las unidades de este tipo construidas
* Mover una unidad de este tipo construida, elegida de manera aleatoria

En el primer caso, simplemente mueve la última unidad en su lista de unidades; en el segundo caso, mueve todas las unidades de la lista a distintos objetivos; finalmente, en el tercer caso, elige un id aleatorio entre 0 y el número de unidades de ese tipo y lo mueve.

El controlador toma en cuenta:
* Al mover exploradores o destructores, esperará a que haya al menos dos (exploradores) o una (destructores) unidad ya presente en la base, a modo de no dejarla desprotegida.
* En el caso de los extractores, el constructor los mueve en muy pocas ocasiones, con una probabilidad muy baja, por lo inefectivo que es mover a los extractores constantemente. También se asegurará de que, al moverlos, vayan siempre a una zona de recursos, y no a otros lugares donde no tendrán ninguna función útil. Son las únicas unidades que no pueden moverse por el controlador a lugares elegidos aleatoriamente.

**Seleccionar los objetivos a los que mover las Unidades**
Para mover a las unidades, el controlador elige lugares del mapa de forma aleatoria, utilizando una lista con todos los objetivos posibles:
* Edificios enemigos, divididos en el más lejano o el más cercano
* Unidades enemigas, divididos en la más lejana, la más cercana, o una aleatoria 
* Edificios aliados y unidades aliadas, con las mismas categorías
* Zonas de extracción de recursos, divididos en la más lejana y la más cercana
* Torres, divididas en la más lejana y la más cercana

Para elegir un objetivo, utiliza un método auxiliar ChooseObjective, que recibe una posición de origen de la unidad que se va a mover, y devuelve un objetivo en base a esta. Se puede especificar si la unidad se moverá a un tipo de objetivo específico, o si puede ser uno arbitrario (RandomObjective).


## Mapa de influencia
(Aunque no funciona, no sabemos la razón pero está implementado) Se compone de una grid de n*m puntos en los cuales se localizan todas las unidades, es decir todas las unidades tienen una coordenada dentro de esta grid a la cual se le aplica una influencia y esta es pasada a sus puntos vecinos de una forma muy similar al algoritmo de A* pero sin necesidad de buscar un objetivo y reduciendo poco a poco en cada iteracion su influencia al resto de puntos

![image](https://user-images.githubusercontent.com/37449976/120860224-966d4d80-c585-11eb-85af-dcedbaab21a9.png)

