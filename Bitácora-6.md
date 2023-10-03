# Bitácora 6
En la sesión del día miércoles 27 se septiembre, se introdujo el concepto de autonomía y los niveles que existen de este. El desafío semanal trata de desarrollar un sistema de autonomía paralela de nivel 3, es decir que sea capaz, sin necesidad de vigilar en todo momento, de reaccionar a estímulos externos por su cuenta, en específico debe poder detectar a un ciudadano de duckietown y frenar en caso de que se encuentre muy cercano para evitar trágicos accidentes.

Para comenzar, gracias a lo presentado en la sesión se pudo conocer qué nodos trabajar y cómo acceder a ellos, ya con ello se tuvo que crear un nuevo nodo nombrado controller que utilice funciones de otros nodos como el detector de patos, la distancia a un pato y el control de velocidad de ruedas. Para el código se indica que cuando el pato se encuentre a cierta distancia, la velocidad de las ruedas sea 0. 

Para probar las distancias, se tomo a un pato que voluntariamente se ofreció para ser un aporte a la seguridad vial, con él se testean distancias que permitan detectar bien al pato. Finalmente se escogió que fueran 16 cm en el eje z, luego de varios intentos que terminaron en atropellos, a la cual el auto tendría velocidad lineal igual a 0.

Lo más complejo del desafío fue encontrar una distancia adecuada y que se detecte bien al pato, ya que al estar en movimiento el auto fue más complejo el enfoque, además a veces se corta la imagen por lo márgenes de la cámara y la luz al no ser constante varía el color que ve el sistema. Esto se solucionó dejando al pato en una superficie que tuviera una iluminación sin variación (más el centro del laboratorio, lejos de las ventanas y en el segundo bloque) y que la distancia no sea tan pequeña. 

Ya terminado el desafío, se nos planteó que ahora sea capaz de seguir al ciudadano y centrarlo en la imagen, por lo cual ya no bastaba con el eje z, si no que se añadió el eje x en las variables para que varíe su velocidad angular, así centra la imagen. Para el código, se modificó el anterior y se añadió además que si el pato se encuentra en el primer  o tercer tercio de la pantalla, tenga velocidad angular para girar.
```ruby
if self.distance > 21:
   speed = -0.5
elif self.distance < 16:
   reverse_speed = 0.5
else:
   if self.x < 320/3:
          lx = 1
   elif self.x > 2*320/3:
          lx = -1
``` 
Ya terminado los desafíos plateados, puedo decir que se aprendí a cómo desarrollar un código que de autonomía para funciones básicas en espacios controlados a un robot, en este caso el auto. Comprendí ideas introductorias sobre la autonomía en vehículos y que se requiere de sistemas complejos para que realice cosas avanzadas, ya que en el mundo real hay muchos estímulos externos y se dependen de varias variables a considerar.