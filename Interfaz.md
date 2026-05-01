<h1>Diseño</h1>

La interfaz fue diseñada pensando en permitir la interacción y control del brazo robótico **Lite6 de UFactory** mediante una plataforma gráfica intuitiva desarrollada en  _QT5 Designer_ con el fin de integrar paginas para la ejecución de tareas de manipulación del robot, dibujo y visión artificial. Su diseño está dividido en módulos funcionales que facilitan la navegación y organización de las distintas operaciones requeridas. Además cuenta con una estética en tonos pastel, principalmente rosa y beige.

Todas las ventanas cuentan con un área principal, con fondo beige claro. Además de que, en la parte izquierda se encuentra un panel lateral de navegación con el título “Menú” en la parte superior. Debajo aparecen los cuatro botones principales:

- Control
- Cámara
- Dibujo
- Trazo

En la primera ventana corresponde al botón **Control**, la cual se muestra en la Figura 1, esta encargada de la manipulación del robot en un espacio tridimensional con flechas. En el área principal se encuentra el conjunto de botones circulares con iconos de figuras geométricas: triángulo para ir hacia 'adelante', cuadrado para ir hacia la 'izquierda' , círculo para ir hacia la 'derecha' y una cruz para ir hacia 'atrás'.
Dos botones circulares verticales a la derecha con flechas hacia arriba y abajo, que parecen corresponder a movimientos en el eje vertical.

En la parte inferior izquierda aparece un icono grande de un brazo robótico estilizado en color rosa oscuro y claro,  para reforzar la temática de la tarea. Y en la esquina inferior derecha se encuentra un botón de casa, utilizado para regresar el robot a la posición de 'home'.


<p align="center">
  <img src="https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/23f70210a3f4516f0cfbf333191b9fb56f8afd15/Images/control.png" width="500">
</p>
<p align="center">
  <b>Figura 1.</b> Ventana uno.
</p>

Para la segunda ventana correspondiente al botón **Cámara**, como se muestra en la Figura 2, implementa el reconocimiento visual y ejecución automática de secuencias. En la sección principal se encuentra la transmisión en tiempo real de la cámara, enfocando la superficie de trabajo que contiene tres figuras geométricas, donde se muestra un indicador de estado con el mensaje “Secuencia completa”, confirmando cuando la secuencia ha sido ejecutada exitosamente.

Para iniciar el programa, se incluye un botón de acción “Iniciar secuencia”, el cual permite ejecutar la rutina automática para posicionar el robot sobre cada figura siguiendo el orden predefinido. En la parte inferior izquierda se presenta un acceso visual asociado al uso de cámara, reforzando la funcionalidad principal de este módulo.

<p align="center">
  <img src="https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/23f70210a3f4516f0cfbf333191b9fb56f8afd15/Images/camara.png" width="500">
</p>
<p align="center">
  <b>Figura 2.</b> Ventana dos.
</p>

Para la tercera ventana se ocupa el botón **Dibujo**, como se muestra en la Figura 3, corresponde a la ejecución de trayectorias mediante archivos de código G con el objetivo de permitirle al usuario cargar un archivo con instrucciones de movimiento previamente definidas para que el robot reproduzca automáticamente un patrón o trazo específico.

En la parte central se encuentra la sección de carga de archivos, donde el usuario puede seleccionar un archivo con extensión .gnc mediante el botón “Cargar gnc”. Debajo se muestra un indicador de estado que informa si existe un archivo cargado correctamente.

Posteriormente,se incluyen botones para establecer la conexión con el robot, posicionar el lápiz sobre la superficie de trabajo y confirmar la altura adecuada del mismo. Buscando reducir errores durante la preparación del sistema, asegurando que el robot se encuentre correctamente configurado antes de ejecutar el dibujo deseado.

<p align="center">
  <img src="https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/23f70210a3f4516f0cfbf333191b9fb56f8afd15/Images/dibujo.png" width="500">
</p>
<p align="center">
  <b>Figura 3.</b> Ventana tres.
</p>


Finalmente la cuarta pantalla corresponde al botón **Trazo**, como se muestra en la Figura 4, se dibujan figuras geométricas predefinidas como:
- Cuadrado de 5 cm de lado
- Triángulo equilátero de 5 cm de lado
- Círculo de 5 cm de diámetro

En la parte superior se presenta una sección de selección visual con tres opciones disponibles representadas mediante un botón gráfico que facilita la interacción. Debajo de la zona de selección se encuentra la secuencia de configuración compuesta por botones para conectar el robot, posicionar el lápiz en la superficie de trabajo y confirmar la acción final de trazado.

<p align="center">
  <img src="https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/23f70210a3f4516f0cfbf333191b9fb56f8afd15/Images/trazo.png" width="500">
</p>
<p align="center">
  <b>Figura 4.</b> Ventana cuatro.
</p>


El diseño general prioriza una distribución clara, accesible y modular, permitiendo una experiencia de usuario organizada para el control y supervisión de las distintas funcionalidades del sistema robótico.


# Código

Una vez finalizado el diseño visual en *Qt Designer*, el archivo `interfaz.ui`, que almacena la descripción de la interfaz en formato XML, fue convertido a código Python ejecutable mediante la herramienta `pyuic6`, incluida en el paquete de PyQt6. El comando utilizado fue el siguiente:

```bash
pyuic6 -x interfaz.ui -o interfaz.py
```

La bandera `-x` indica que se genere un bloque `if __name__ == "__main__"` al final del archivo, lo que permite ejecutar `interfaz.py` de forma independiente para previsualizar la ventana sin necesidad de `main.py`. La bandera `-o` especifica el nombre del archivo de salida.

## Archivo `interfaz.py`

[interfaz.py](https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/main/Python/interfaz.py)

El archivo `interfaz.py` contiene la clase `Ui_MainWindow`, que define y configura todos los elementos visuales de la aplicación. Su función es exclusivamente declarativa: no tiene conexiones entre botones y acciones, solo la construcción de los widgets y su disposición en pantalla.

La clase expone dos métodos principales:

- **`setupUi(MainWindow)`**: crea y posiciona todos los widgets dentro de la ventana. Aquí se definen geometrías, paletas de color, fuentes, íconos y estilos CSS mediante `setStyleSheet`. Es el método más extenso del archivo.
- **`retranslateUi(MainWindow)`**: asigna los textos visibles de la interfaz — títulos, etiquetas y textos de botones — de forma separada al resto de la configuración. Esta separación facilita la internacionalización de la aplicación en caso de que se requiera en el futuro.

Internamente, `setupUi` construye dos grandes bloques:

- **Panel lateral** (`frame`): contiene el título "Menú" y los cuatro botones de navegación: *Control*, *Cámara*, *Dibujo* y *Trazo*, con su paleta de colores en tonos rosa y beige.
- **Área principal** (`stackedWidget`): un widget de tipo `QStackedWidget` que apila las cuatro páginas funcionales: `p_control`, `p_camara`, `p_dibujo` y `p_trazo`, mostrando solo una a la vez según la navegación del usuario. Cada página contiene sus propios widgets, botones y etiquetas de estado, todos nombrados de forma descriptiva para facilitar su referencia desde `main.py`.

## Archivo `main.py`

[main.py](https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/main/Python/main.py)

`main.py` es el punto de entrada de la aplicación y contiene la clase `MainApp`, que hereda de `QMainWindow`. Su responsabilidad es conectar la interfaz visual definida en `interfaz.py` con los módulos de lógica que controlan el robot, la cámara y las trayectorias.

Al inicializarse, `MainApp` instancia `Ui_MainWindow` y llama a `setupUi` para construir la ventana. A partir de ese momento actúa como intermediario entre los eventos del usuario, clics en botones, selección de archivos y los hilos de trabajo que operan en segundo plano.

```python
# ── Navegación del menú ──────────────────────────────────────
        self.ui.bt_control.clicked.connect(lambda: self.ui.stackedWidget.setCurrentWidget(self.ui.p_control))
        self.ui.bt_camara.clicked.connect(self.iniciar_camara)
        self.ui.bt_secuencia.clicked.connect(self.iniciar_secuencia)
        self.ui.bt_dIbujo.clicked.connect( lambda: self.ui.stackedWidget.setCurrentWidget(self.ui.p_dibujo))
        self.ui.bt_trazo.clicked.connect(  lambda: self.ui.stackedWidget.setCurrentWidget(self.ui.p_trazo))
```

Cada módulo funcional del sistema tiene su propio hilo (`QThread`) importado desde un archivo independiente:

- `HiloControl` desde `control.py`
- `HiloCamara` y `HiloSecuencia` desde `camara.py`
- `HiloDibujo` desde `dibujo.py`
- `HiloTrazo` desde `trazo.py`

El uso de hilos es fundamental para que las operaciones del robot, que pueden tardar varios segundos o minutos, no bloqueen la interfaz gráfica mientras se ejecutan. La comunicación entre los hilos y la UI se realiza exclusivamente a través de señales Qt (`pyqtSignal`), siguiendo el patrón recomendado por PyQt para entornos multihilo.

Además de gestionar la navegación entre páginas mediante el `stackedWidget`, `main.py` se encarga de detener los hilos activos al cambiar de sección, por ejemplo, pausar la cámara al navegar a otra página y de liberar todos los recursos al cerrar la aplicación a través del método `closeEvent`.

El detalle de cómo `main.py` interactúa con cada módulo específico se describe en las páginas correspondientes a cada función.