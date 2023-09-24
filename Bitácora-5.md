# Bitácora 5

En la sesión del día miércoles 20 de septiembre se vieron operaciones y conceptos matemáticos en sistemas 2D y 3D (vectores y matrices), luego se mostró de manera sencilla como es una cámara pinhole y la matemática que hay detrás, por último se explica la calibración de la cámara tanto de forma teórica como práctica. En conjunto con lo anterior, se presentan 3 desafíos a realizar durante la reunión, los cuales son explicados a continuación.

### Desafío 1: Estimar la distancia del robot al objeto detectado
_Comentario: Antes de realizar el desafío, se mejoró el detector de patos realizado en la sesión anterior._
Se inició desarrollando este desafío, para ello como equipo utilizamos el template de detección de patos, ya que en el hay una variable de utilidad, la cual es la altura h del rectángulo que encierra al objeto. Fue de utilidad la matemática vista de la cámara pinhole, ya que se obtiene una fórmula para hacer una estimación de la distancia a partir de la altura real del pato, h y la distancia focal (que se encuentra en un archivo interno de la cámara), además en la presentación se explica la importancia de colocar el objeto centrado en la cámara debido a la distorsión en los bordes, lo cual ayudó para comprobar si funciona el código.

### Desafío 2: Mejorar el detector para otro tipo de objetos
Se escogió mejorarlo para un objeto de color diferente, en este caso una pieza roja, para ello recordamos la presentación anterior de Open CV, primero se detecta el rango en sistema HSV para las variables del color del objeto, ya con ello se hace el mismo código realizado en la sesión anterior (se hizo en el mismo template) para que lo encierre en un rectángulo, para finalmente probar si funciona lo cual hizo correctamente. Los conceptos de utilidad estaban en el ppt anterior.

### Desafío 3: Calibrar la cámara del robot