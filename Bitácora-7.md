# Bitácora 7
En las sesiones de los días miércoles 4 y 11 de octubre, se realizó una presentación de Machine Learning donde se mostraron metodologías que existen y ejemplos de aplicaciones como clasificación de datos/información. Además se experimentó las limitaciones que tienen algunas y cómo dependiendo de la distribución de datos se pueden escoger métodos más eficaces. También se presentaron los proyectos a trabajar el resto del semestre.

En la segunda sesión se indicó que el proyecto de nuestro grupo será el Duckiedrone, además se realizó el desafío semanal que fue aplicar Machine Learning para detectar y encerrar patos en la imagen del Duckiebot. Para realizar la tarea, como equipo utilizamos el template dispuesto para ello y se utiliza la red entrenada que fue cargada de training-pkg para detectar a los patos.

Como el Machine Learning fue entregado por el equipo de Duckietown no experimentamos directamente la creación de la red, pero gracias a la presentación se puede comprender que hay detrás de la metodología, en este caso se explicó que se le pasan imágenes de patos para que se entrene y pueda saber que es y no es un ciudadano de Duckietown, resultando ser más eficiente al no solo utilizar el color para discriminar. Esta se usa en el código como un clasificador en cascada:
``` ruby
 self.sub = rospy.Subscriber("/duckiebot/camera_node/image/raw", Image, self.callback)
 self.detector = cv2.CascadeClassifier("cascade3_LBP.xml")
 self.pub = rospy.Publisher("/duckiebot/camera", Image, queue_size=10)
```
Para esta actividad no hubo mayor complejidad al estar ya realizado el template, pero luego se comenzó a trabajar en la carta Gantt para el proyecto en el resto del semestre, además instalamos la aplicación Cleanflight para el control del dron, lo cual al ser un nuevo sistema requerirá de práctica y tiempo para comprenderlo.

### Aprendizaje
Se comprendió de manera introductoria qué es el Machine Learning y con los ejemplos de Machine Learning Playground se logró entender que se debe de elegir correctamente cual utilizar dependiendo de cómo es la información que se tiene, ya que por la naturaleza del método, en algunos casos puede generar errores en la selección. Además se comprende que es más eficaz la red entrenada que un sistema de detección por solo color. 