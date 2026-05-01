<h1>Diseño</h1>

La interfaz fue diseñada pensando en permitir la interacción y control del brazo robótico **Lite6 de UFactory** mediante una plataforma gráfica intuitiva desarrollada en  _QT5 Designer_ con el fin de integrar paginas para la ejecución de tareas de manipulación del robot, dibujo y visión artificial. Su diseño está dividido en módulos funcionales que facilitan la navegación y organización de las distintas operaciones requeridas. Además cuenta con una estética en tonos pastel, principalmente rosa y beige.

Todas las ventanas cuentan con un área principal, con fondo beige claro. Además,de que en la parte izquierda se encuentra un panel lateral de navegación con el título “Menú” en la parte superior. Debajo aparecen los cuatro botones principales:

- Control
- Cámara
- Dibujo
- Trazo

En la primera ventana que se despliega se muestra en la Figura 1, la cual esta encargada de la manipulación del robot en un espacio tridimensional con flechas. En el área principal se encuentra el conjunto de botones circulares con iconos de figuras geométricas: triángulo para ir hacia 'adelante', cuadrado para ir hacia la 'izquierda' , círculo para ir hacia la 'derecha' y una cruz para ir hacia 'atrás'.
Dos botones circulares verticales a la derecha con flechas hacia arriba y abajo, que parecen corresponder a movimientos en el eje vertical.

En la parte inferior izquierda aparece un icono grande de un brazo robótico estilizado en color rosa oscuro y claro,  para reforzar la temática de la tarea. Y en la esquina inferior derecha se encuentra un botón de casa, utilizado para regresar el robot a la posición de 'home'.


<p align="center">
  <img src="https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/23f70210a3f4516f0cfbf333191b9fb56f8afd15/Images/control.png" width="500">
</p>
<p align="center">
  <b>Figura 1.</b> Ventana uno.
</p>

Para la segunda pantalla, como se muestra en la Figura 2, se implementa el reconocimiento visual y ejecución automática de secuencias. En la sección principal se encuentra la transmisión en tiempo real de la cámara, enfocando la superficie de trabajo que contiene tres figuras geométricas, donde se muestra un indicador de estado con el mensaje “Secuencia completa”, confirmando cuando la secuencia ha sido ejecutada exitosamente.

Para iniciar el programa, se incluye un botón de acción “Iniciar secuencia”, el cual permite ejecutar la rutina automática para posicionar el robot sobre cada figura siguiendo el orden predefinido. En la parte inferior izquierda se presenta un acceso visual asociado al uso de cámara, reforzando la funcionalidad principal de este módulo.

<p align="center">
  <img src="https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/23f70210a3f4516f0cfbf333191b9fb56f8afd15/Images/camara.png" width="500">
</p>
<p align="center">
  <b>Figura 1.</b> Ventana dos.
</p>



Para la segunda ventana, se incluye un módulo de dibujo automatizado que permite seleccionar figuras geométricas predefinidas, como:
- Cuadrado de 5 cm de lado
- Triángulo equilátero de 5 cm de lado
- Círculo de 5 cm de diámetro

Estas trayectorias son generadas automáticamente para reproducir las figuras sobre una superficie física.

La interfaz también incorpora una sección para la ejecución de trayectorias definidas mediante archivos de código G, donde el usuario puede cargar un archivo y el sistema interpreta los comandos para replicar el patrón especificado.

Finalmente, se integra un módulo de visión artificial para reconocimiento de figuras geométricas mediante cámara. Este sistema detecta un triángulo, cuadrado y círculo colocados sobre una hoja, identifica su ubicación y posiciona el robot sobre cada figura siguiendo una secuencia predefinida.

El diseño general prioriza una distribución clara, accesible y modular, permitiendo una experiencia de usuario organizada para el control y supervisión de las distintas funcionalidades del sistema robótico.
<h1>Código</h1>