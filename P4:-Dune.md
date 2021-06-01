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
* **Utilizando un Enum de posibles objetivos, controla las posiciones a las que puede ordenar a sus unidades que se muevan, sean objetivos enemigos, aliados o neutros.
* **Utilizando un Enum de posibles movimientos, controla qué unidades, y cuántas de estas moverá en un determinado momento.
* **Posee una interfaz simple que indica la cantidad de dinero que tiene el controlador en un determinado momento.