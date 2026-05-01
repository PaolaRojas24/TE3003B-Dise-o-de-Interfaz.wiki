Esta cuarta función se encarga de implementar el pipeline completo de visión por computadora para detectar figuras geométricas (triángulo, cuadrado, círculo) en una imagen de cámara y convertir su posición en píxeles a coordenadas del sistema de referencia del robot, para luego moverlo de forma autónoma a cada figura en secuencia.
Donde se se ejecutan dos hilos de Qt (QThread):
    • HiloCamara — transmite frames de la cámara a la interfaz sin lógica de robot.
    • HiloSecuencia — ejecuta el pipeline completo: detección → transformación → movimiento de robot, en orden fijo: Triángulo → Cuadrado → Círculo.

## Parámetros de configutación 
**Conexión**

Donde se define la url para realizar la conexión a la cámara del celular previamente calibrado, valores para la conexión al robot y la altura final de end efector
```python
CAM_URL  = 'http://10.50.88.149:4747/video'   # Stream de DroidCam
ROBOT_IP = '172.23.254.167'                   # IP del xArm
SPEED    = 30    # mm/s
MVACC    = 200   # mm/s²
Z_TRABAJO = 150  # Altura final del efector sobre la pieza (mm)
```

**Intrínsecos de cámara**

Obtenidos por medio de un código para la calibración de la cámara, usando un tablero 7x5 cuadros de 40 mm
```python
fx, fy         = 1078.65, 1077.06   # Distancias focales (px)
cx_img, cy_img = 626.20,  253.81    # Centro óptico (px)
h_cam          = 300.0              # Altura de la cámara sobre la mesa (mm)
cy_horiz       = -392.4             # Horizonte proyectado (calculado con tilt=31°)
```
**Transformación cámara →  base robot**

Se utiliza una configuración de cámara fija en el espacio de trabajo, donde la transformación que lleva a un punto de coordenadas de la cámara al sistema de la base del robot se expresa como:

**P_robot = T_BASE_CAM · P_cam**

Donde **T_BASE_CAM** es una matriz homogénea de 4x4 compuesta por una rotación R y una traslación t.
```python
# Mapeo de ejes confirmado físicamente:
#   +Xc (derecha imagen)  →  +Y robot
#   +Yc (abajo imagen)    →  -Z robot
#   +Zc (profundidad)     →  -X robot
R = np.array([[ 0,  0, -1],
              [ 1,  0,  0],
              [ 0, -1,  0]])

t = np.array([592.0, 159.0, 250.0])  # mm, medido y calibrado en el setup
```
t representa la posición de la cámara respecto al origen de la base del robot en mm.

## Detección de las figuras 
**Función detectar(frame)**

Es la función base que comparten los tres detectores, es decir, una función detectar para cada figura respetando la misma lógica. Aplica el siguiente pipeline sobre cada frame:
- Conversión a escala de grises.
- Suavizado con filtro gaussiano 5×5 para reducir ruido.
- Detección de bordes con Canny (umbrales 50 / 150).
- Extracción de contornos externos con findContours.
- Filtrado por área mínima (1000 px²) para descartar ruido.
- Aproximación poligonal de cada contorno con approxPolyDP (tolerancia 4%).
- Evaluación del criterio específico de cada figura.
- Retorno de la figura de mayor área que cumpla el criterio, o None.

Recibe (approx, area, perimetro, w, h) y retorna una tupla (nombre, color_BGR) o None.

**Criterios por figura**

| Función | Criterio |
|-----------|----------|
| det_triangulo | Número de vértices == 3. Color: amarillo (0, 255, 255).|
| det_cuadrado | Número de vértices == 4. Si aspect_ratio ∈ [0.85, 1.15] → Cuadrado; si no → Rectángulo. Color: rojo (0, 0, 255)|
| det_circulo| Circularidad = 4π·área / perímetro² > 0.75. Color: azul (255, 0, 0).|

## Transformación pixel a coordenadas del robot
**Modelo de cámara pinhole**

La función pixel_a_robot(px, py) convierte el centroide de una figura en coordenadas del robot en tres pasos:
- Paso 1: Profundidad dinámica

La cámara está inclinada 31° hacia abajo. La distancia real al plano de trabajo no es constante: depende de la posición vertical del objeto en la imagen. Se calcula usando la geometría de la cámara y su altura física sobre la mesa:
```python
z_cam = h_cam * fy / (py - cy_horiz)
```
Donde cy_horiz es el píxel vertical correspondiente al horizonte . Objetos más arriba en la imagen (cy pequeño) están más lejos → mayor z_cam.

- Paso 2: Proyeción inversa

Con la profundidad calculada, se obtienen las coordenadas 3D en el sistema de la cámara:
```python
Xc = (px - cx_img) * z_cam / fx
Yc = (py - cy_img) * z_cam / fy
Zc = z_cam
```
-Paso 3: Transformación al sistema robot

```python
P_cam   = [Xc, Yc, Zc, 1.0]
P_robot = T_BASE_CAM @ P_cam
```
## Hilos QT
**HiloCamara**

Solo captura y emite frames. No tiene lógica de detección ni robot. Se usa para mostrar video en la interfaz cuando la secuencia no está activa.

**HiloSecuencia**

Hilo principal. Conecta el robot, abre la cámara y ejecuta el pipeline completo en bucle:

```python
SECUENCIA = [det_triangulo, det_cuadrado, det_circulo]

while activo and idx < len(SECUENCIA):
    det = SECUENCIA[idx](frame)          # solo detecta la figura activa
    if det: frames_conf += 1
    else:   frames_conf  = 0

    if frames_conf >= FRAMES_REQUERIDOS: # 5 frames estables antes de mover
        pos = pixel_a_robot(det['cx'], det['cy'])
        arm.set_position(x=pos[0], y=pos[1], z=Z_TRABAJO, ...)
        idx += 1                         # pasar a la siguiente figura
```
La condición de 5 frames consecutivos antes de ejecutar el movimiento evita falsos positivos por ruido o detecciones inestables.

| Función | Criterio |
|-----------|----------|
|Señal: frame_listo | Frame anotado (contornos + etiquetas) para visualización en la UI.|
|Señal: estado_actualizado | Texto de estado ('Moviendo a Triángulo…', '✔ Cuadrado listo', etc.).|
|Señal: terminado | Emitida al completar las 3 figuras.|
|Señal: error | Emitida ante cualquier excepción.|
|Método: detener() | Interrumpe el bucle limpiamente.|

## Calibráción

Se usó el script en python con 14 imágenes de un tablero de ajedrez de 7×5 cuadros (40 mm cada uno). El error de reproyección obtenido fue 0.088 px, clasificado como BUENA calibración. Los parámetros obtenidos (fx, fy, cx, cy, dist) se guardan en NuevaCalibracion.yaml y se leen manualmente en la sección de configuración del módulo.

La matriz de rotación R se determinó analizando el mapeo físico de ejes: se movió el robot en cada eje y se observó la dirección correspondiente en la imagen. El vector de traslación t se ajustó iterativamente:

- Se posicionó el robot manualmente sobre una figura conocida.
- Se comparó la 'Pos actual' del robot con la 'Pos calculada' por pixel_a_robot.
- Se sumó la diferencia como offset al vector t.
- Se repitió hasta que la diferencia fue menor a 5 mm.

# Integración con la interfaz `main.py`

`main.py` integra el módulo de cámara a través de dos hilos y tres métodos principales.

### Importación

```python
from camara import HiloCamara, HiloSecuencia
```


### Estado en `__init__`

```python
self.hilo_cam = None   # feed de video simple
self.hilo_seq = None   # secuencia automática con robot
```

Los botones del menú conectan los métodos correspondientes:

```python
self.ui.bt_camara.clicked.connect(self.iniciar_camara)
self.ui.bt_secuencia.clicked.connect(self.iniciar_secuencia)

# Al navegar a otra página se detiene la cámara
self.ui.bt_control.clicked.connect(self.detener_camara)
self.ui.bt_dIbujo.clicked.connect(self.detener_camara)
self.ui.bt_trazo.clicked.connect(self.detener_camara)
```

### Flujo de ejecución

**1. `iniciar_camara()`** — arranca `HiloCamara`, que solo captura y emite frames. No conecta el robot. Se usa para previsualizar la cámara sin ejecutar la secuencia.

**2. `iniciar_secuencia()`** — detiene el feed simple (si está corriendo), deshabilita el botón para evitar doble arranque, e instancia `HiloSecuencia`. Conecta tres señales:
- `frame_listo` → `actualizar_frame()`: muestra el frame anotado en el `QLabel` de la interfaz.
- `estado_actualizado` → `lbl_estado_cam.setText()`: actualiza el texto de estado en pantalla con mensajes como `"⏳ Moviendo a Triángulo…"` o `"✔ Cuadrado listo"`.
- `terminado` → `secuencia_terminada()`: reactiva el botón y reanuda el feed simple.

**3. `detener_camara()`** — llama a `.detener()` y `.wait()` en ambos hilos si están corriendo, y los pone a `None`. También se llama en `closeEvent` para asegurar un cierre limpio.

**4. `actualizar_frame(imagen)`** — recibe el `QImage` emitido por cualquiera de los dos hilos y lo escala al tamaño del `lbl_camara` manteniendo la proporción.


### Diagrama de estados

```
bt_camara        →  HiloCamara  →  frame_listo  →  actualizar_frame()
bt_secuencia     →  HiloSecuencia →  frame_listo  →  actualizar_frame()
                                  →  estado_actualizado → lbl_estado_cam
                                  →  terminado   →  secuencia_terminada()
bt_control/etc   →  detener_camara() → para ambos hilos
```

<h1>Resultados</h1>
Antes de ver el video de resultados, es importante tomar en cuenta como se encuentran colocados los elementos los cuales se muestran en la Figura 1.


<p align="center">
  <img src="https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/dd717fbbd5fd0201962e1bd3b927680de3a4ae53/Images/evidencia.jpeg" width="700">
</p>
<p align="center">
  <b>Figura 1.</b> Espacio de trabajo.
</p>

[Ver video en YouTube](https://youtu.be/0PdoeNe1Udw)

## Codigo 
[control.py](https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/main/Python/control.py)
