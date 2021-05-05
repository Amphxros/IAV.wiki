## P3: El fantasma de la opera

Proyecto realizado por el grupo 10 de la asignatura de IAV del año 2020/2021 compuesto por:
|Amparo Rubio Bellón | Marcos Llinares Montes | Alejandro Plázer Arnaz | Liyuan Li |Jorge Zurdo Izquierdo|
|--|--|--|--|--|

Este proyecto muestra la implementación de una IA capaz de tomar decisiones mediante la implementación de arboles de comportamiento y maquinas de estado. Para ello se ha representado la obra del fantasma de la opera en forma de "videojuego".
## Introduccion
![imagen](https://user-images.githubusercontent.com/37513637/117190761-1ade7c00-ade0-11eb-9529-b41fea7cc8fb.png)
Esquema del teatro

El escenario se representa mediante un grafo donde se conectan las estancias tal y como se puede observar en la imagen donde se encuentran los personajes de nuestra obra:

- **El vizconde: **  Representa al jugador, se mueve con los controles
- **La cantante: ** Es el personaje que nos toca salvar, sin embargo mientras tiene que hacer su trabajo, cantar en el escenario, cada X tiempo se tomará un descanso en las bambalinas y podrá ser secuestrada por el fantasma mientras no haya público mirando.
- **El fantasma: ** Su principal objetivo será secuestrar a la cantante sin embargo para ello tendrá que espantar al público si ella está cantando

## Mecánicas y controles
* **Movimiento [Flechas o WASD]:** moverá el vizconde por el mapa.
* **Interactuar [E]:** interactuará con diferentes objetos, arreglando las lamparas o golpeando los instrumentos del fantasma.

### Sistema de cámaras.
Esta demo tiene una serie de cámaras que podemos cambiar con distintas teclas:
- **Cam Jugador[P]**
- **Cam Cantante[O]**
- **Cam Fantasma[I]**
- **Cam General[U]**

## Implementación

## Pruebas

