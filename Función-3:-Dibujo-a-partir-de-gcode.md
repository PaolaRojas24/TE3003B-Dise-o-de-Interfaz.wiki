Esta función permite al usuario cargar un archivo G-code desde la interfaz gráfica y ejecutar el dibujo de forma automática con el cobot **Lite6 de UFACTORY**, conectado por Ethernet. La lógica está distribuida en dos archivos: `dibujo.py`, que contiene toda la interacción con el robot, y `main.py`, que maneja la interfaz gráfica y conecta los eventos del usuario con la lógica del robot.

Su flujo completo de uso es el siguiente:

1. Usuario entra a la página "Dibujo"
2. Presiona [📂 Cargar .gnc] → selecciona el archivo
3. Presiona [🤖 Conectar robot] → robot va a posición base
4. Presiona [⬇ Bajar lápiz] N veces hasta que el lápiz toque el papel
5. Presiona [▶ Confirmar altura] → robot comienza a trazar el G-code
6. Al terminar → robot regresa a home

# Archivo `dibujo.py`

[dibujo.py](https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/main/Python/dibujo.py)

Este archivo encapsula toda la comunicación con el cobot dentro de un `QThread`, lo que permite que el robot opere en segundo plano sin bloquear la interfaz.

## 1. Imports y configuración

Para poder comunicarse con el robot desde un hilo secundario de Qt, se importan tanto las clases del SDK de xArm como las herramientas de concurrencia de PyQt5. Además, se definen las constantes de configuración que determinan la posición base del dibujo y la velocidad de movimiento.

```python
import warnings
warnings.filterwarnings("ignore")   # suprime el warning de pyserial

import os, sys, re
from PyQt5.QtCore import QThread, pyqtSignal, QMutex, QWaitCondition

sys.path.append(os.path.join(os.path.dirname(__file__), '../../..'))
from xarm.wrapper import XArmAPI

IP     = "172.23.254.167"   # IP fija del Lite6 por Ethernet
BASE_X = 150                # coordenada X de la posición base de dibujo (mm)
BASE_Y = 320                # coordenada Y
BASE_Z = 140                # coordenada Z (altura de la superficie)
SPEED  = 100                # velocidad de movimiento (mm/s)
```

El `sys.path.append` apunta al SDK de xArm, que vive en una carpeta diferente al archivo de la interfaz. La IP es fija porque el Lite6 siempre opera en la misma red local. Las coordenadas `BASE_X`, `BASE_Y` y `BASE_Z` definen el origen del dibujo en el espacio de trabajo del robot, y todos los puntos del G-code se calculan relativos a ellas.

## 2. Definición de la clase y señales

La clase `HiloDibujo` hereda de `QThread`, lo que le permite ejecutarse en un hilo separado al de la interfaz. Las señales definen los tres eventos que el hilo puede comunicar hacia la UI: que el robot está listo, que terminó correctamente, o que ocurrió un error.

```python
class HiloDibujo(QThread):
    terminado        = pyqtSignal()       # emitida al finalizar el dibujo
    error            = pyqtSignal(str)    # emitida si ocurre una excepción
    listo_para_bajar = pyqtSignal()       # emitida cuando el robot llegó a posición base
```

Las señales (`pyqtSignal`) son el mecanismo seguro de Qt para comunicar el hilo secundario con la UI. Nunca se modifica la interfaz directamente desde el hilo, siempre a través de señales. Esto es fundamental para evitar condiciones de carrera y crashes en la aplicación.

## 3. Constructor y atributos de sincronización

Además de guardar la ruta del archivo, el constructor inicializa los mecanismos de sincronización que permiten pausar y reanudar el hilo de forma segura desde los botones de la interfaz.

```python
def __init__(self, ruta_archivo):
    super().__init__()
    self.ruta_archivo = ruta_archivo  # ruta al archivo .gnc seleccionado
    self.altura       = 1             # mm acumulados de descenso del lápiz
    self._mutex       = QMutex()      # controla acceso concurrente a los flags
    self._espera      = QWaitCondition()  # pausa el hilo hasta recibir un evento
    self._bajar       = False         # flag: usuario presionó "Bajar"
    self._iniciar     = False         # flag: usuario presionó "Confirmar"
```

`QMutex` y `QWaitCondition` son la clave del sistema de ajuste de altura: permiten **pausar el hilo del robot** mientras el usuario coloca el lápiz, sin usar `sleep()` ni bloquear la UI. El `QMutex` garantiza que solo un hilo a la vez pueda leer o modificar los flags `_bajar` e `_iniciar`, mientras que `QWaitCondition` es el mecanismo que permite dormir y despertar el hilo de forma eficiente.

## 4. Comunicación con la UI

Cuando el usuario presiona un botón en la interfaz, `main.py` llama a uno de estos dos métodos. Su única responsabilidad es activar el flag correspondiente y despertar al hilo para que procese el evento.

```python
def bajar_un_mm(self):
    """Llamado por bt_bajar: activa el flag y despierta el hilo."""
    self._mutex.lock()
    self._bajar = True
    self._espera.wakeAll()
    self._mutex.unlock()

def confirmar_inicio(self):
    """Llamado por bt_confirmar: activa el flag y despierta el hilo."""
    self._mutex.lock()
    self._iniciar = True
    self._espera.wakeAll()
    self._mutex.unlock()
```

El patrón funciona así: el hilo está dormido esperando (`_espera.wait()`), y cada vez que el usuario presiona un botón, el método correspondiente activa un flag y llama a `wakeAll()` para despertar el hilo. El `mutex` se adquiere antes de modificar el flag y se libera inmediatamente después, lo que garantiza que el hilo del robot siempre lea un valor consistente.

## 5. Método `run()` — flujo principal

El método `run()` es el punto de entrada del hilo. Contiene toda la secuencia de movimientos del robot, desde la inicialización hasta el regreso a home, y se divide en cuatro etapas claramente delimitadas.

### 5.1 Inicialización del robot

Antes de cualquier movimiento, el robot se habilita, se configura en modo posición y se lleva a la posición home como punto de partida conocido. Luego se posiciona sobre el área de dibujo.

```python
arm = XArmAPI(IP)
arm.motion_enable(enable=True)
arm.set_mode(0)       # modo posición
arm.set_state(state=0)
arm.move_gohome(wait=True)

# Posición inicial sobre el papel
arm.set_position(x=BASE_X, y=BASE_Y, z=BASE_Z + 50,
                 roll=180, pitch=0, yaw=0, speed=SPEED, wait=True)
arm.set_position(x=BASE_X, y=BASE_Y, z=BASE_Z,
                 roll=180, pitch=0, yaw=0, speed=SPEED, wait=True)

self.listo_para_bajar.emit()  # avisa a la UI que habilite los botones
```

El robot primero va a `BASE_Z + 50` (50 mm sobre la superficie) para luego descender a `BASE_Z`. Este movimiento en dos pasos evita colisiones al posicionarse lateralmente sobre el área de trabajo. Al llegar a la posición base, se emite la señal `listo_para_bajar` para que la UI habilite los controles de ajuste de altura.

### 5.2 Bucle de ajuste de altura

Una vez en posición, el hilo entra en un bucle de espera donde permanece dormido hasta recibir una acción del usuario. Esto permite al operador bajar el lápiz gradualmente hasta que haga contacto con el papel antes de comenzar el dibujo.

```python
while True:
    self._mutex.lock()
    while not self._bajar and not self._iniciar:
        self._espera.wait(self._mutex)   # hilo duerme aquí

    if self._bajar:
        self._bajar = False
        self._mutex.unlock()
        arm.set_position(
            x=BASE_X, y=BASE_Y, z=BASE_Z - self.altura,
            roll=180, pitch=0, yaw=0, speed=SPEED, wait=True
        )
        self.altura += 1   # acumula mm bajados

    elif self._iniciar:
        self._iniciar = False
        self._mutex.unlock()
        break   # salir del bucle y empezar a dibujar
```

Cada vez que el usuario presiona **⬇ Bajar lápiz**, el robot desciende 1 mm adicional. La variable `self.altura` acumula el total de descenso, que después se usa como referencia de altura al trazar el G-code. Cuando el usuario presiona **▶ Confirmar altura**, el bucle termina y la ejecución continúa con el dibujo.

### 5.3 Lectura y ejecución del G-code

Con la altura confirmada, el hilo lee el archivo línea por línea y mueve el robot a cada coordenada encontrada. La altura de dibujo se mantiene constante en `BASE_Z - self.altura` durante todo el trazado.

```python
with open(self.ruta_archivo) as gcode:
    for line in gcode:
        coord = re.findall(r'[XY].?\d+.\d+', line.strip())
        if coord:
            xx = float(coord[0].split('X')[1])
            yy = float(coord[1].split('Y')[1])
            arm.set_position(
                x=BASE_X - xx,
                y=BASE_Y - yy,
                z=BASE_Z - self.altura,
                roll=180, pitch=0, yaw=0,
                speed=SPEED, wait=True
            )
```

La expresión regular `r'[XY].?\d+.\d+'` extrae los valores de coordenadas X e Y de cada línea del G-code. Los valores se restan de `BASE_X` y `BASE_Y` para centrar el dibujo respecto a la posición base del robot,de esta forma, el origen del G-code (0,0) coincide con `(BASE_X, BASE_Y)` en el espacio del robot. El parámetro `wait=True` garantiza que el robot complete cada movimiento antes de pasar al siguiente punto, lo que es esencial para la precisión del trazado.

### 5.4 Finalización

Una vez procesadas todas las líneas del archivo, el robot sube, regresa a home y se desconecta de forma ordenada. La señal `terminado` notifica a la UI para que rehabilite los controles.

```python
arm.set_position(x=BASE_X, y=BASE_Y, z=BASE_Z + 50,
                 roll=180, pitch=0, yaw=0, speed=SPEED, wait=True)
arm.move_gohome(wait=True)
arm.disconnect()
self.terminado.emit()
```

El robot sube primero 50 mm antes de moverse lateralmente hacia home, siguiendo el mismo principio de la inicialización: evitar colisiones con objetos sobre la superficie de trabajo. Finalmente, `arm.disconnect()` libera la conexión Ethernet con el Lite6 de forma limpia.

---

# Integración con la interfaz `main.py`

La clase `MainApp` en `main.py` actúa como intermediaria entre la interfaz gráfica y la lógica del robot. Su responsabilidad es escuchar los eventos de los botones, crear y controlar el `HiloDibujo`, y actualizar los elementos visuales de la UI en respuesta a las señales que emite el hilo. A continuación se describen las partes de `main.py` directamente relacionadas con la función de dibujo.

## 1. Import y sys.path

Para que Python pueda encontrar `dibujo.py` — que vive en una carpeta diferente a `main.py` — es necesario agregar su ruta al path de búsqueda de módulos antes de importarlo.

```python
import sys, os
from PyQt5.QtWidgets import QApplication, QMainWindow, QFileDialog, QMessageBox
from PyQt5 import QtGui, QtCore
from interfaz import Ui_MainWindow

sys.path.append(os.path.join(os.path.dirname(__file__),
                '../xArm-Python-SDK/example/wrapper/common'))
from dibujo import HiloDibujo
```

`os.path.dirname(__file__)` devuelve la carpeta donde se encuentra `main.py`. Desde ahí, la ruta `../xArm-Python-SDK/example/wrapper/common` sube un nivel y baja hasta la carpeta donde vive `dibujo.py`, que forma parte del repositorio del SDK de xArm.

## 2. Inicialización en `__init__`

Al arrancar la aplicación se declaran las variables de estado y se conectan los cuatro botones de la página Dibujo a sus métodos correspondientes.

```python
self.ruta_gnc = None   # ruta del archivo .gnc cargado
self.hilo     = None   # referencia al HiloDibujo activo

# Conectar botones de la página Dibujo
self.ui.bt_cargar.clicked.connect(self.cargar_archivo)
self.ui.bt_iniciar.clicked.connect(self.conectar_robot)
self.ui.bt_bajar.clicked.connect(self.bajar_lapiz)
self.ui.bt_confirmar.clicked.connect(self.confirmar_altura)
```

`self.hilo` guarda una referencia al hilo activo. Esto es importante para poder llamar a sus métodos (`bajar_un_mm`, `confirmar_inicio`) desde los botones, y también para evitar que el objeto sea eliminado por el recolector de basura de Python mientras el robot todavía se está moviendo.

## 3. Cargar archivo

Al presionar **📂 Cargar .gnc**, se abre el explorador de archivos del sistema operativo filtrado para mostrar únicamente archivos G-code. Una vez seleccionado, se guarda la ruta y se habilita el botón de conexión.

```python
def cargar_archivo(self):
    ruta, _ = QFileDialog.getOpenFileName(
        self, "Seleccionar archivo G-code", "",
        "GNC Files (*.gnc *.ngc);;All Files (*)"
    )
    if ruta:
        self.ruta_gnc = ruta
        nombre = ruta.split("/")[-1]
        self.ui.lbl_archivo.setText(f"✔ {nombre}")
        self.ui.bt_iniciar.setEnabled(True)   # habilitar botón conectar
```

`QFileDialog.getOpenFileName` abre el explorador de archivos nativo del sistema operativo. El filtro `*.gnc *.ngc` muestra únicamente archivos G-code, lo que reduce la posibilidad de que el usuario seleccione un archivo incompatible. El botón **🤖 Conectar robot** permanece deshabilitado hasta que se cargue un archivo válido, evitando lanzar el hilo sin una ruta definida.

## 4. Lanzar el hilo

Al presionar **🤖 Conectar robot**, se crea una nueva instancia de `HiloDibujo`, se conectan sus señales a los métodos de la UI y se lanza el hilo. Los botones se deshabilitan para evitar que el usuario los presione mientras el robot está en movimiento.

```python
def conectar_robot(self):
    self.ui.bt_iniciar.setEnabled(False)
    self.ui.bt_cargar.setEnabled(False)
    self.ui.lbl_archivo.setText("⏳ Conectando robot...")

    self.hilo = HiloDibujo(self.ruta_gnc)
    self.hilo.listo_para_bajar.connect(self.mostrar_controles_altura)
    self.hilo.terminado.connect(self.dibujo_terminado)
    self.hilo.error.connect(self.dibujo_error)
    self.hilo.start()
```

Las tres señales del hilo se conectan a sus métodos correspondientes **antes** de llamar a `.start()`. Esto garantiza que ninguna señal se emita sin un receptor conectado, lo cual podría ocurrir si el hilo arrancara muy rápido antes de que se establecieran las conexiones.

## 5. Controles de altura

Estos tres métodos implementan el sistema de ajuste interactivo de altura. `mostrar_controles_altura` se activa automáticamente por la señal del hilo; los otros dos responden a los botones del usuario.

```python
def mostrar_controles_altura(self):
    self.ui.bt_bajar.setEnabled(True)
    self.ui.bt_confirmar.setEnabled(True)
    self.ui.lbl_archivo.setText("⬇ Ajusta la altura del lápiz")

def bajar_lapiz(self):
    if self.hilo:
        self.hilo.bajar_un_mm()   # llama al método del hilo

def confirmar_altura(self):
    if self.hilo:
        self.ui.bt_bajar.setEnabled(False)
        self.ui.bt_confirmar.setEnabled(False)
        self.ui.lbl_archivo.setText("⏳ Dibujando...")
        self.hilo.confirmar_inicio()
```

`mostrar_controles_altura` se activa por la señal `listo_para_bajar` del hilo, lo que significa que los botones solo se habilitan cuando el robot ya está físicamente en posición. La verificación `if self.hilo` en `bajar_lapiz` y `confirmar_altura` previene llamadas a un hilo que ya terminó o que aún no fue creado.

## 6. Callbacks de finalización

Estos dos métodos responden a las señales de resultado del hilo: `terminado` cuando el dibujo se completó correctamente, y `error` cuando ocurrió una excepción. En ambos casos se restauran los botones para permitir un nuevo ciclo.

```python
def dibujo_terminado(self):
    self.ui.lbl_archivo.setText("✅ ¡Dibujo completado!")
    self.ui.bt_cargar.setEnabled(True)
    self.ui.bt_iniciar.setEnabled(True)

def dibujo_error(self, msg):
    self.ui.lbl_archivo.setText("❌ Error")
    self.ui.bt_cargar.setEnabled(True)
    self.ui.bt_iniciar.setEnabled(True)
    QMessageBox.critical(self, "Error del robot", f"Ocurrió un error:\n{msg}")
```

En caso de error, `QMessageBox.critical` muestra una ventana de alerta con el mensaje de la excepción capturada en el hilo. Rehabilitar los botones en ambos casos es importante para que el usuario pueda reintentar sin necesidad de reiniciar la aplicación.

---

# Resultados

Para esta demostración, se utilizó un archivo G-code generado en Inkscape a partir de la imagen de Baymax mostrada en la Figura 1. El archivo fue cargado directamente desde la interfaz y ejecutado sin modificaciones adicionales.

<p align="center">
  <img src="https://github.com/PaolaRojas24/TE3003B/blob/main/Images/baymax.jpg" width="400"/>
</p>
<p align="center"><em>Figura 1. Imagen de referencia utilizada como base para generar el archivo G-code en Inkscape.</em></p>

La Figura 2 muestra el resultado final del dibujo realizado por el Lite6 sobre papel, siguiendo las coordenadas extraídas del archivo G-code. El trazado conserva con fidelidad la forma general de la imagen de referencia.

<p align="center">
  <img src="https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/main/Images/baymax.jpeg" width="400"/>
</p>
<p align="center"><em>Figura 2. Dibujo realizado por el Lite6 a partir del archivo G-code generado.</em></p>

Para ver la interacción completa entre la interfaz y el movimiento del Lite6, incluyendo el proceso de ajuste de altura y la ejecución del dibujo en tiempo real, se puede consultar el siguiente video:

[Ver video en YouTube](https://youtu.be/CJpLnNXjst4)