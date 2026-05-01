Esta función permite al usuario seleccionar una de tres figuras geométricas: cuadrado, triángulo equilátero o círculo, desde la interfaz gráfica, y ordenar al cobot **Lite6 de UFACTORY** que la trace sobre papel de forma automática. A diferencia de la función de dibujo por G-code, aquí las trayectorias no provienen de un archivo externo sino que se calculan matemáticamente en tiempo de ejecución a partir de las dimensiones definidas en el código. La lógica está distribuida en dos archivos: `trazo.py`, que contiene la generación de trayectorias y la comunicación con el robot, y `main.py`, que gestiona la interfaz y conecta las acciones del usuario con el hilo del robot.

Su flujo completo de uso es el siguiente:

1. Usuario entra a la página "Trazo"
2. Presiona uno de los tres botones de figura: [🔲 Cuadrado], [🔺 Triángulo] o [⭕ Círculo]
3. Presiona [🤖 Conectar robot] → robot va a posición base
4. Presiona [⬇ Bajar lápiz] N veces hasta que el lápiz toque el papel
5. Presiona [▶ Confirmar y trazar] → robot traza la figura seleccionada
6. Al terminar → robot regresa a home

# Archivo `trazo.py`

[trazo.py](https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/main/Python/trazo.py)

Este archivo encapsula la generación de trayectorias geométricas y toda la comunicación con el cobot dentro de un `QThread`, permitiendo que el robot opere en segundo plano sin bloquear la interfaz. El sistema de ajuste de altura es idéntico al de `dibujo.py`, reutilizando el mismo patrón de `QMutex` y `QWaitCondition`.

## 1. Imports y configuración

Al igual que en `dibujo.py`, se importan las herramientas de concurrencia de PyQt5 y el SDK de xArm. Se añade `math` para el cálculo de las coordenadas del triángulo y el círculo.

```python
import warnings
warnings.filterwarnings("ignore")

import os, sys, math
from PyQt5.QtCore import QThread, pyqtSignal, QMutex, QWaitCondition

sys.path.append(os.path.join(os.path.dirname(__file__), '../../..'))
from xarm.wrapper import XArmAPI

IP     = "172.23.254.167"   # IP fija del Lite6 por Ethernet
BASE_X = 150                # coordenada X de la posición base (mm)
BASE_Y = 320                # coordenada Y
BASE_Z = 140                # coordenada Z (altura de la superficie)
SPEED  = 50                 # velocidad de movimiento (mm/s) — más lenta que en dibujo
LADO   = 50                 # tamaño de la figura: 5 cm expresados en mm
```

La velocidad `SPEED = 50` es deliberadamente más baja que en la función de dibujo, ya que las figuras geométricas requieren mayor precisión en los vértices y curvas. `LADO = 50` define el tamaño de todas las figuras en milímetros (5 cm), y es la única constante que habría que modificar para cambiar la escala del trazo.

## 2. Definición de la clase y señales

La clase `HiloTrazo` sigue exactamente la misma estructura que `HiloDibujo`: hereda de `QThread` y expone las mismas tres señales para comunicarse con la UI.

```python
class HiloTrazo(QThread):
    terminado        = pyqtSignal()
    error            = pyqtSignal(str)
    listo_para_bajar = pyqtSignal()
```

Mantener la misma interfaz de señales que `HiloDibujo` permite que `main.py` conecte ambos hilos de forma simétrica, con los mismos métodos de callback para ambas funciones.

## 3. Constructor y atributos de sincronización

El constructor recibe la figura seleccionada como cadena de texto e inicializa los mismos mecanismos de sincronización usados en `dibujo.py`.

```python
def __init__(self, figura):
    super().__init__()
    self.figura   = figura    # "cuadrado", "triangulo" o "circulo"
    self.altura   = 1
    self._mutex   = QMutex()
    self._espera  = QWaitCondition()
    self._bajar   = False
    self._iniciar = False
```

`self.figura` determina qué método de generación de trayectoria se ejecutará al confirmar la altura. Los demás atributos son idénticos a `HiloDibujo` y cumplen el mismo propósito: acumular el descenso del lápiz y controlar el bucle de espera.

## 4. Métodos de comunicación UI → hilo

Igual que en `dibujo.py`, estos métodos son el puente entre los botones de la interfaz y el hilo del robot.

```python
def bajar_un_mm(self):
    self._mutex.lock()
    self._bajar = True
    self._espera.wakeAll()
    self._mutex.unlock()

def confirmar_inicio(self):
    self._mutex.lock()
    self._iniciar = True
    self._espera.wakeAll()
    self._mutex.unlock()
```

El patrón de `mutex` + `wakeAll()` garantiza que el flag sea visible para el hilo del robot en el momento exacto en que este comprueba su valor, evitando condiciones de carrera entre el hilo de la UI y el hilo del robot.

## 5. Generación de trayectorias

Esta es la parte central y diferenciadora de `trazo.py`: los tres métodos que calculan las coordenadas de cada figura geométricamente, centradas en `(BASE_X, BASE_Y)`.

### 5.1 Cuadrado

Las cuatro esquinas se calculan desplazando `LADO/2` en cada dirección desde el centro. El primer punto se repite al final para cerrar la figura.

```python
def _puntos_cuadrado(self):
    mitad = LADO / 2
    return [
        (BASE_X - mitad, BASE_Y - mitad),   # esquina inferior izquierda
        (BASE_X + mitad, BASE_Y - mitad),   # esquina inferior derecha
        (BASE_X + mitad, BASE_Y + mitad),   # esquina superior derecha
        (BASE_X - mitad, BASE_Y + mitad),   # esquina superior izquierda
        (BASE_X - mitad, BASE_Y - mitad),   # cerrar figura
    ]
```

La lista devuelve 5 puntos: las 4 esquinas más el punto inicial repetido al final. Esto garantiza que el robot regrese exactamente al punto de partida, cerrando el cuadrado sin levantar el lápiz.

### 5.2 Triángulo equilátero

La altura del triángulo se calcula con la fórmula geométrica `h = (√3 / 2) × lado`. Los tres vértices se distribuyen simétricamente alrededor del centroide en `(BASE_X, BASE_Y)`.

```python
def _puntos_triangulo(self):
    h = (math.sqrt(3) / 2) * LADO
    return [
        (BASE_X,            BASE_Y - (h * 2/3)),   # vértice superior
        (BASE_X + LADO / 2, BASE_Y + (h / 3)),     # vértice inferior derecho
        (BASE_X - LADO / 2, BASE_Y + (h / 3)),     # vértice inferior izquierdo
        (BASE_X,            BASE_Y - (h * 2/3)),   # cerrar figura
    ]
```

El centroide de un triángulo equilátero divide la altura en proporción 2:1 desde el vértice superior. Por eso el vértice superior está a `h × 2/3` sobre el centro, y los vértices inferiores están a `h / 3` bajo el centro. Esto asegura que la figura quede perfectamente centrada en la posición base.

### 5.3 Círculo

Al ser una figura curva, el círculo no puede trazarse con puntos exactos. Se aproxima dividiendo la circunferencia en 36 segmentos de 10° cada uno, lo que produce un trazado visualmente suave.

```python
def _dibujar_circulo(self, arm, z_dibujo):
    radio = LADO / 2
    pasos = 36
    for i in range(pasos + 1):
        angulo = (2 * math.pi / pasos) * i
        x = BASE_X + radio * math.cos(angulo)
        y = BASE_Y + radio * math.sin(angulo)
        arm.set_position(x=x, y=y, z=z_dibujo,
                         roll=180, pitch=0, yaw=0,
                         speed=SPEED, wait=True)
```

`range(pasos + 1)` genera 37 puntos: los 36 segmentos más el punto inicial repetido al final para cerrar el círculo. El radio es `LADO / 2`, es decir, 25 mm, lo que da un diámetro de 5 cm. Con 36 pasos, cada segmento representa un arco de aproximadamente 4.4 mm, suficientemente pequeño para que el trazado se vea continuo.

## 6. Método `run()` — flujo principal

El método `run()` sigue la misma estructura de cuatro etapas que `dibujo.py`: inicialización, ajuste de altura, trazado y finalización.

### 6.1 Inicialización del robot

```python
arm = XArmAPI(IP)
arm.motion_enable(enable=True)
arm.set_mode(0)
arm.set_state(state=0)
arm.move_gohome(wait=True)

arm.set_position(x=BASE_X, y=BASE_Y, z=BASE_Z + 50,
                 roll=180, pitch=0, yaw=0, speed=100, wait=True)
arm.set_position(x=BASE_X, y=BASE_Y, z=BASE_Z,
                 roll=180, pitch=0, yaw=0, speed=100, wait=True)

self.listo_para_bajar.emit()
```

El acercamiento en dos pasos (primero `BASE_Z + 50`, luego `BASE_Z`) es el mismo que en `dibujo.py`: previene colisiones al posicionarse lateralmente sobre el área de trabajo antes de descender.

### 6.2 Bucle de ajuste de altura

```python
while True:
    self._mutex.lock()
    while not self._bajar and not self._iniciar:
        self._espera.wait(self._mutex)

    if self._bajar:
        self._bajar = False
        self._mutex.unlock()
        arm.set_position(
            x=BASE_X, y=BASE_Y, z=BASE_Z - self.altura,
            roll=180, pitch=0, yaw=0, speed=100, wait=True
        )
        self.altura += 1

    elif self._iniciar:
        self._iniciar = False
        self._mutex.unlock()
        break
```

El funcionamiento es idéntico al de `dibujo.py`: el hilo duerme hasta recibir un evento, baja 1 mm por cada pulsación del botón, y sale del bucle al confirmar la altura. El valor acumulado en `self.altura` se usará como referencia de profundidad durante el trazado.

### 6.3 Trazado de la figura

Con la altura confirmada, se selecciona el método de trazado según la figura elegida. Para cuadrado y triángulo se itera sobre una lista de puntos; para el círculo se llama al método dedicado.

```python
z_dibujo = BASE_Z - self.altura

if self.figura == "cuadrado":
    puntos = self._puntos_cuadrado()
    arm.set_position(x=puntos[0][0], y=puntos[0][1], z=BASE_Z,
                     roll=180, pitch=0, yaw=0, speed=SPEED, wait=True)
    for x, y in puntos:
        arm.set_position(x=x, y=y, z=z_dibujo,
                         roll=180, pitch=0, yaw=0, speed=SPEED, wait=True)

elif self.figura == "triangulo":
    puntos = self._puntos_triangulo()
    arm.set_position(x=puntos[0][0], y=puntos[0][1], z=BASE_Z,
                     roll=180, pitch=0, yaw=0, speed=SPEED, wait=True)
    for x, y in puntos:
        arm.set_position(x=x, y=y, z=z_dibujo,
                         roll=180, pitch=0, yaw=0, speed=SPEED, wait=True)

elif self.figura == "circulo":
    arm.set_position(x=BASE_X + LADO/2, y=BASE_Y, z=BASE_Z,
                     roll=180, pitch=0, yaw=0, speed=SPEED, wait=True)
    self._dibujar_circulo(arm, z_dibujo)
```

Para cuadrado y triángulo, el robot primero se posiciona sobre el punto inicial con el lápiz en alto (`z=BASE_Z`) y luego desciende a `z_dibujo` al comenzar el trazado. Para el círculo, el punto de inicio es el extremo derecho de la circunferencia `(BASE_X + LADO/2, BASE_Y)`, que corresponde al ángulo 0° en la parametrización trigonométrica.

### 6.4 Finalización

```python
arm.set_position(x=BASE_X, y=BASE_Y, z=BASE_Z + 50,
                 roll=180, pitch=0, yaw=0, speed=100, wait=True)
arm.move_gohome(wait=True)
arm.disconnect()
self.terminado.emit()
```

Al completar el trazado, el robot sube 50 mm, regresa a home y se desconecta. La señal `terminado` notifica a la UI para rehabilitar los botones de selección de figura y permitir un nuevo ciclo.

# Integración con la interfaz `main.py`

La integración de la función de trazo en `main.py` sigue exactamente el mismo patrón que la función de dibujo. La diferencia principal es que aquí existe una etapa previa de selección de figura antes de conectar el robot, y que los tres botones de figura (`pushButton_8`, `pushButton_9`, `pushButton_10`) participan activamente en el flujo.

## 1. Import

`HiloTrazo` se importa junto con los demás módulos del robot, desde la misma carpeta del SDK.

```python
from trazo import HiloTrazo
```

## 2. Inicialización en `__init__`

Se declaran las variables de estado y se conectan los siete botones involucrados en la función de trazo.

```python
self.hilo_trazo = None    # referencia al HiloTrazo activo
self.figura_sel = None    # figura seleccionada por el usuario

# Botones de selección de figura
self.ui.pushButton_8.clicked.connect(lambda: self.seleccionar_figura("cuadrado"))
self.ui.pushButton_9.clicked.connect(lambda: self.seleccionar_figura("triangulo"))
self.ui.pushButton_10.clicked.connect(lambda: self.seleccionar_figura("circulo"))

# Botones de trazo
self.ui.bt_iniciar_trazo.clicked.connect(self.conectar_robot_trazo)
self.ui.bt_bajar_trazo.clicked.connect(self.bajar_lapiz_trazo)
self.ui.bt_confirmar_trazo.clicked.connect(self.confirmar_trazo)
```

Los tres botones de figura usan `lambda` para pasar el nombre de la figura como argumento, evitando tener que definir un método separado por cada figura.

## 3. Selección de figura

Al presionar uno de los botones de figura, se guarda la selección y se habilita el botón de conexión.

```python
def seleccionar_figura(self, figura):
    self.figura_sel = figura
    self.ui.lbl_trazo.setText(f"✔ {figura.capitalize()} seleccionado")
    self.ui.bt_iniciar_trazo.setEnabled(True)
```

El botón **🤖 Conectar robot** permanece deshabilitado hasta que se seleccione una figura, previniendo que el hilo se lance sin saber qué figura trazar.

## 4. Lanzar el hilo

Al presionar **🤖 Conectar robot**, se deshabilitan los botones de figura para evitar cambiar la selección mientras el robot ya está en movimiento, y se lanza el hilo con la figura seleccionada.

```python
def conectar_robot_trazo(self):
    self.ui.bt_iniciar_trazo.setEnabled(False)
    self.ui.pushButton_8.setEnabled(False)
    self.ui.pushButton_9.setEnabled(False)
    self.ui.pushButton_10.setEnabled(False)
    self.ui.lbl_trazo.setText("⏳ Conectando robot...")

    self.hilo_trazo = HiloTrazo(self.figura_sel)
    self.hilo_trazo.listo_para_bajar.connect(self.mostrar_controles_trazo)
    self.hilo_trazo.terminado.connect(self.trazo_terminado)
    self.hilo_trazo.error.connect(self.trazo_error)
    self.hilo_trazo.start()
```

Deshabilitar los tres botones de figura una vez iniciada la conexión es importante para garantizar que `self.figura_sel` no cambie mientras el hilo ya está corriendo y esperando en el bucle de ajuste de altura.

## 5. Controles de altura

Estos métodos son funcionalmente idénticos a los de la función de dibujo, operando sobre los widgets específicos de la página Trazo.

```python
def mostrar_controles_trazo(self):
    self.ui.bt_bajar_trazo.setEnabled(True)
    self.ui.bt_confirmar_trazo.setEnabled(True)
    self.ui.lbl_trazo.setText("⬇ Ajusta la altura del lápiz")

def bajar_lapiz_trazo(self):
    if self.hilo_trazo:
        self.hilo_trazo.bajar_un_mm()

def confirmar_trazo(self):
    if self.hilo_trazo:
        self.ui.bt_bajar_trazo.setEnabled(False)
        self.ui.bt_confirmar_trazo.setEnabled(False)
        self.ui.lbl_trazo.setText("⏳ Trazando figura...")
        self.hilo_trazo.confirmar_inicio()
```

`mostrar_controles_trazo` se activa por la señal `listo_para_bajar` del hilo, asegurando que el usuario solo pueda interactuar con los controles de altura cuando el robot ya esté físicamente en posición.

## 6. Callbacks de finalización

Al terminar, se rehabilitan todos los botones de la página para permitir seleccionar y trazar una nueva figura sin reiniciar la aplicación.

```python
def trazo_terminado(self):
    self.ui.lbl_trazo.setText("✅ ¡Figura completada!")
    self.ui.pushButton_8.setEnabled(True)
    self.ui.pushButton_9.setEnabled(True)
    self.ui.pushButton_10.setEnabled(True)
    self.ui.bt_iniciar_trazo.setEnabled(True)

def trazo_error(self, msg):
    self.ui.lbl_trazo.setText("❌ Error")
    self.ui.pushButton_8.setEnabled(True)
    self.ui.pushButton_9.setEnabled(True)
    self.ui.pushButton_10.setEnabled(True)
    self.ui.bt_iniciar_trazo.setEnabled(True)
    QMessageBox.critical(self, "Error de trazo", f"Ocurrió un error:\n{msg}")
```

En caso de error, además de mostrar el `QMessageBox` con el detalle de la excepción, se rehabilitan los botones de figura para que el usuario pueda seleccionar de nuevo y reintentar sin cerrar la aplicación.

# Resultados

La función fue probada con las tres figuras disponibles. La Figura 1 muestra un ejemplo del resultado obtenido con el Lite6 trazando sobre papel, donde se puede apreciar la precisión del trazado geométrico generado a partir de las coordenadas calculadas en `trazo.py`.

<p align="center">
  <img src="https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/main/Images/figuras.jpeg" width="400"/>
</p>
<p align="center"><em>Figura 1. Figuras trazadas por el Lite6 mediante coordenadas calculadas geométricamente.</em></p>

Para ver la interacción completa entre la interfaz y el movimiento del Lite6, incluyendo el proceso de selección de figura, ajuste de altura y ejecución del trazo en tiempo real, se puede consultar el siguiente video:

[Ver video en YouTube](https://youtu.be/AMOMnL8w33Y)