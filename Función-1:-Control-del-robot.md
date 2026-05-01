# Control de Posición del End Effector

La primera función de la interfaz es el manejo manual de la posición del End Effector. Para ello se crearon **6 botones** en la interfaz, dos por cada eje (`+` y `-`), que permiten mover el efector final a lo largo de los ejes **X**, **Y** y **Z**.

<p align="center">
  <img src="https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/23f70210a3f4516f0cfbf333191b9fb56f8afd15/Images/control.png" width="500">
</p>
<p align="center">
  <b>Figura 1.</b> Ventana de Control de Robot.
</p>

# Código `control.py`

## 1. Variables base

Primero se definen las variables base para el manejo del robot:

```python
IP    = "172.23.254.167"   # Dirección IP del robot en la red
SPEED = 30                 # Velocidad en mm/s
MVACC = 200                # Aceleración en mm/s²
DELTA = 5                  # Desplazamiento (mm) por cada clic en un botón
```

- **`IP`**: dirección donde se encuentra el COBOT en la red local.
- **`SPEED`** y **`MVACC`**: definen qué tan rápido y con qué aceleración se desplaza el brazo.
- **`DELTA`**: la cantidad de milímetros que avanza el End Effector cada vez que se presiona un botón.

## 2. Manejo de hilos y sincronización

Para evitar que la interfaz se congele mientras el robot ejecuta un movimiento, el control se realiza en un **hilo aparte** (`QThread`). Además, se utilizan mecanismos de sincronización (`QMutex` y `QWaitCondition`) para evitar conflictos cuando varios eventos intentan enviar comandos al robot al mismo tiempo:

- **`QMutex`**: garantiza que solo un hilo a la vez modifique las variables compartidas.
- **`QWaitCondition`**: mantiene al hilo dormido hasta que llega un nuevo comando.

## 3. Función `run()`

Una vez definidas las variables base y los mecanismos de sincronización, se ejecuta la función `run()`, que es la que realiza propiamente el control del COBOT.

Funciona de la siguiente manera:

1. **Conexión e inicialización** del brazo robótico:

```python
   arm = XArmAPI(IP)
   arm.motion_enable(enable=True)
   arm.set_mode(0)
   arm.set_state(state=0)
```

2. **Espera de un comando** proveniente de los botones de la interfaz.

3. **Lectura de la posición actual** del End Effector mediante `arm.get_position()`, lo que devuelve las coordenadas y la orientación actual:

```python
   x, y, z, roll, pitch, yaw = current
```

4. **Aplicación del desplazamiento** sobre el eje correspondiente, sumando o restando `DELTA` según el botón presionado:

```python
   eje, delta = comando
   if   eje == "x": x += delta
   elif eje == "y": y += delta
   elif eje == "z": z += delta
```

5. **Envío de la nueva posición al robot**, conservando la orientación original (`roll`, `pitch`, `yaw`):

```python
   code = arm.set_position(
       x=x, y=y, z=z,
       roll=roll, pitch=pitch, yaw=yaw,
       speed=SPEED, mvacc=MVACC,
       wait=True
   )
```

   El parámetro `wait=True` hace que el robot complete el movimiento antes de aceptar uno nuevo.

De esta forma, el usuario puede mover manualmente el End Effector en pasos discretos de **5 mm** sobre cualquiera de los tres ejes, sin bloquear la interfaz gráfica y con manejo seguro de errores.

# Integración con la interfaz `main.py`

Cada uno de los 6 botones de movimient, está conectado a métodos del hilo de control:

```python
self.ui.pushButton.clicked.connect(  lambda: self.hilo_ctrl.mover("x", -DELTA))
self.ui.pushButton_2.clicked.connect(lambda: self.hilo_ctrl.mover("x", +DELTA))
self.ui.pushButton_4.clicked.connect(lambda: self.hilo_ctrl.mover("y", -DELTA))
self.ui.pushButton_3.clicked.connect(lambda: self.hilo_ctrl.mover("y", +DELTA))
self.ui.pushButton_5.clicked.connect(lambda: self.hilo_ctrl.mover("z", +DELTA))
self.ui.pushButton_6.clicked.connect(lambda: self.hilo_ctrl.mover("z", -DELTA))
...
```

<div align="center">

| Botón          | Acción   | Método invocado          |
|----------------|----------|--------------------------|
| `pushButton`   | Mover −X | `mover("x", -DELTA)`     |
| `pushButton_2` | Mover +X | `mover("x", +DELTA)`     |
| `pushButton_4` | Mover −Y | `mover("y", -DELTA)`     |
| `pushButton_3` | Mover +Y | `mover("y", +DELTA)`     |
| `pushButton_5` | Mover +Z | `mover("z", +DELTA)`     |
| `pushButton_6` | Mover −Z | `mover("z", -DELTA)`     |

</div>

# Codigo

[control.py](https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/main/Python/control.py)

[main.py](https://github.com/PaolaRojas24/TE3003B-Dise-o-de-Interfaz/blob/main/Python/main.py#L43-L50)

# Resultados
A continuación, se muestra un video con los resultados de esta función:

[Ver video en YouTube](https://youtu.be/c9Hkz-vFOws)