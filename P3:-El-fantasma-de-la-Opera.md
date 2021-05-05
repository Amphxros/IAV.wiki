## P3: El fantasma de la opera

Proyecto realizado por el grupo 10 de la asignatura de IAV del año 2020/2021 compuesto por:
|Amparo Rubio Bellón | Marcos Llinares Montes | Alejandro Plázer Arnaz | Liyuan Li |Jorge Zurdo Izquierdo|
|--|--|--|--|--|

Este proyecto muestra la implementación de una IA capaz de tomar decisiones mediante la implementación de arboles de comportamiento y maquinas de estado. Para ello se ha representado la obra del fantasma de la opera en forma de "videojuego".
## Introduccion
![image](https://user-images.githubusercontent.com/18735746/117212182-4e2e0480-adfa-11eb-8660-8c55e7a517a8.png)

Esquema del teatro

El escenario se representa mediante un grafo donde se conectan las estancias tal y como se puede observar en la imagen donde se encuentran los personajes de nuestra obra:

- **El vizconde:**  Representa al jugador, se mueve con los controles
- **La cantante:** Es el personaje que nos toca salvar, sin embargo mientras tiene que hacer su trabajo, cantar en el escenario, cada X tiempo se tomará un descanso en las bambalinas y podrá ser secuestrada por el fantasma mientras no haya público mirando.
- **El fantasma:** Su principal objetivo será secuestrar a la cantante sin embargo para ello tendrá que espantar al público si ella está cantando

## Mecánicas y controles
* **Movimiento [Flechas o WASD]:** moverá el vizconde por el mapa.
* **Interactuar [E]:** interactuará con diferentes objetos, arreglando las lamparas o golpeando los instrumentos del fantasma.

### Sistema de cámaras.
Esta demo tiene una serie de cámaras que podemos cambiar con distintas teclas:
- **Cam Jugador[P]**
![image](https://user-images.githubusercontent.com/18735746/117212294-7453a480-adfa-11eb-96d5-b11627ca317f.png)
- **Cam Cantante[O]**
![image](https://user-images.githubusercontent.com/18735746/117212583-ce546a00-adfa-11eb-9956-564e2cfaa58b.png)
- **Cam Fantasma[I]**
![image](https://user-images.githubusercontent.com/18735746/117212684-ef1cbf80-adfa-11eb-8498-28293acdd9a4.png)
- **Cam General[U]**
![image](https://user-images.githubusercontent.com/18735746/117212516-bd0b5d80-adfa-11eb-896e-e356ebded62a.png)

## Implementación

## Pruebas

