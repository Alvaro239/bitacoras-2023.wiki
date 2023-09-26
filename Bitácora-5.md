# Bitácora 5

En la sesión del día miércoles 20 de septiembre se vieron operaciones y conceptos matemáticos en sistemas 2D y 3D (vectores y matrices), también se mostró de manera sencilla la cámara pinhole y la matemática que hay detrás, por último se explica la calibración de la cámara tanto de forma teórica como práctica. 

En conjunto con lo anterior, se presentan 3 desafíos a realizar durante la reunión, los cuales son explicados a continuación.

### Desafío 1: Estimar la distancia del robot al objeto detectado
_Comentario: Antes de realizar el desafío, se mejoró el detector de patos realizado en la sesión anterior._

Se inició desarrollando este desafío, para ello como equipo utilizamos el template de detección de patos, ya que en el hay una variable de utilidad, la cual es la altura h del rectángulo que encierra al objeto. 

Fue de ayuda la matemática vista de la cámara pinhole en la sesión, ya que se obtiene una fórmula para hacer una estimación de la distancia a partir de la altura real del pato(d_r), h y la distancia focal(f) (que se encuentra en un archivo interno de la cámara), además en la presentación se explica la importancia de colocar el objeto centrado en la cámara debido a la distorsión en los bordes, lo cual ayudó para comprobar si funciona el código. La medida de la distancia la calculamos con el siguiente código:
```ruby
if AREA>300: #Filtrar por tamao de blobs
   x,y,w,h = cv2.boundingRect(cnt)
   d_r = 2.97
   f = 174.9
   p = h
   D_r = d_r*f/p
   print(D_r)
else:
   None
```

### Desafío 2: Mejorar el detector para otro tipo de objetos
Se escogió mejorar el detector para un objeto de color diferente, en este caso una pieza roja, para ello recordamos la presentación anterior de Open CV, primero se detecta el rango en sistema HSV para las variables del color del objeto, ya con ello se hace el mismo código realizado en la sesión anterior (se hizo en el mismo template) para que lo encierre en un rectángulo, para finalmente probar si funciona lo cual hizo correctamente. Los conceptos de utilidad estaban en el ppt anterior.
```ruby
cv2.rectangle(image, (x,y), (x+w,y+h), (150,150,0), 2) #para encerrar en rectángulo
```

### Desafío 3: Calibrar la cámara del robot
Con los códigos e instrucciones de las diapositivas se logró calibrar la cámara, ya que bastaba con seguir los pasos para obtener los valores que permiten lograr el desafío. Luego de instalar el nodo y ejecutar el calibrador, se nos prestó un a tablero de calibración, el cual se debía mover por el eje x e y, girar y acercar a la cámara, para que el sistema pueda corregir las líneas verticales y horizontales donde se distorsiona, ya con el análisis completo se debió esperar alrededor de 30 segundos para obtener los números que debían ser colocados en el el vector que permite calibrar la cámara, lo cual fue explicado en la sesión.
```ruby
 $ roslaunch duckietown intrinsic_calibration.launch veh:=duckiebot
raw:=true
#para ejecutar calibrador
```

Ya terminados los desafíos y viendo que funcionan correctamente, se logra ver que ninguno generó mayor complejidad, aunque el que más tardó fue el desafío número 3 al tener que completar los ejes con la tabla de calibración y luego tener que esperar el proceso interno del sistema, además tuvimos una complicación con un código pero fue resuelto con ayuda de un trabajador de Duckietown.

Finalmente luego de las actividades, se logra comprender una forma de obtener la distancia de un objeto que ve la cámara, pero que tiene complicaciones como que se debe conocer variables externas a las que capta la cámara, como las medidas de altura o ancho, además que debe estar centrado para evitar la distorsión, pero que existen otras maneras más complejas que logran una mejor aproximación de la distancia. Además se entiende como poder calibrar una cámara, en este caso de ojo de pez, para que las líneas queden rectas y no se doblen. 