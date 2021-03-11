# P1 Flautista de Hamelin

## Introduccion

El prototipo muestra una demo de comportamientos de IA de movimiento:

* El Flautista de Hamelín contará con controles de dirección en manos del usuario y podrá tocar la flauta, que resultará en 2 comportamientos, el perro dejará de seguir al Flautista para huir de él, y las Ratas comenzarán a seguirle.
* El Perro tendrá un comportamiento de seguimiento (Seek) al flautista excepto cuando toque la flauta, que huirá de él (flee).
* Las Ratas camparán a sus anchas hasta que el flautista toque la flauta, en ese caso se dirigirán hacia el flautista manteniendo un comportamiento de bandada (Steering Behavior)

## Controles
El jugador puede mover al Flautista con las flechas direccionales (← ↑ ↓ →) y tocar la flauta manteniendo el espacio.  
Tocar la flauta envía un mensaje a todos los oyentes para que alteren sus comportamientos

## Comportamientos

* Arrive
* Seek
* Flee

## Comportamientos Adicionales