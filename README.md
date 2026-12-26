# PUTT SENSOR v2.2
### PUTTGOLF360° — Sistema de putter inteligente

**Firmware:** PUTT SENSOR v2.2  
**Plataforma:** ESP32-C3 Super Mini  
**Comunicación:** Bluetooth Low Energy (BLE)  
**Protocolo:** PUTTGOLF360° Enlace C  
**Control central:** Raspberry Pi 5

---

## 1. Descripción general

PUTT SENSOR es un sistema electrónico integrado en un putter de golf que permite detectar impactos y comunicar los eventos a la plataforma PUTTGOLF360°.

El sistema utiliza dos sensores principales:

- **Sensor piezoeléctrico con comparador LM393:** detección digital del impacto.
- **IMU BMI160:** medición de orientación y movimiento del putter.

El ESP32-C3 procesa las señales de los sensores y transmite los eventos mediante BLE a una Raspberry Pi 5.

La Raspberry Pi es la autoridad central de la partida. Gestiona los estados de juego, el cronómetro y la comunicación con el sistema de control de los hoyos.

### Arquitectura general

```text
┌──────────────────────────┐
│       PUTTER             │
│                          │
│  Piezoeléctrico / LM393  │
│  IMU BMI160              │
│  ESP32-C3 Super Mini     │
│                          │
└────────────┬─────────────┘
             │
             │ Bluetooth BLE
             │ Enlace C
             ▼
┌──────────────────────────┐
│       RASPBERRY PI 5     │
│                          │
│  Cliente BLE             │
│  Motor de juego          │
│  Control de rondas       │
│  Gestión de eventos      │
└────────────┬─────────────┘
             │
             │ USB Serial
             ▼
┌──────────────────────────┐
│     ARDUINO MEGA 2560    │
│                          │
│  Control de hoyos        │
│  Sensores de arena       │
│  Indicadores LED         │
└──────────────────────────┘
```

---

## 2. Hardware utilizado

| Componente | Descripción |
|---|---|
| Microcontrolador | ESP32-C3 Super Mini |
| Sensor de impacto | Piezoeléctrico con comparador LM393 |
| Sensor de movimiento | BMI160 |
| Indicador externo | HW-478 RGB |
| Indicador integrado | LED de la placa ESP32-C3 |
| Comunicación | Bluetooth Low Energy |

### 2.1 Configuración del entorno

- Arduino IDE.
- Paquete de placas ESP32 by Espressif Systems: **3.3.7**.
- Placa: ESP32-C3 Super Mini.

Se utiliza la versión 3.3.7 del paquete ESP32 porque la versión 4.0.0 presentó problemas de compatibilidad con la biblioteca BLE utilizada durante el desarrollo.

---

## 3. Conexiones eléctricas

### 3.1 Sensor de impacto LM393

| Pin del sensor | Conexión |
|---|---|
| G | GND |
| V | Alimentación compatible |
| DO | GPIO1 del ESP32 |
| AO | Sin conectar |

**Importante:** el firmware utiliza exclusivamente la salida digital DO.

La salida analógica AO se excluyó debido al ruido detectado durante las pruebas, que provocaba falsos impactos.

La señal DO debe tener niveles eléctricos compatibles con el ESP32-C3. No conectar directamente un elemento piezoeléctrico sin acondicionamiento eléctrico.

### 3.2 Sensor BMI160

| BMI160 | ESP32-C3 |
|---|---|
| SDA | GPIO4 |
| SCL | GPIO3 |
| VCC | Alimentación compatible con el módulo |
| GND | GND |

Dirección I²C detectada durante las pruebas:

```text
0x68
```

Identificador de chip reportado:

```text
0xD1
```

### 3.3 Indicador RGB HW-478

Configuración de cátodo común.

| Canal | GPIO |
|---|---|
| Rojo (R) | GPIO5 |
| Verde (G) | GPIO6 |
| Azul (B) | GPIO7 |
| Común | GND |

Los canales se activan mediante nivel HIGH, según el montaje reportado.

### 3.4 LED integrado

| Elemento | GPIO |
|---|---|
| LED integrado | GPIO8 |

El LED integrado indica el estado READY del putter:

- Encendido: putter listo.
- Apagado: putter no listo, desarmado o en pausa.

---

## 4. Funcionamiento del sistema

El firmware administra la detección local del impacto y el estado operativo recibido desde la Raspberry Pi.

La detección de impactos está condicionada por el estado de juego y la preparación física del putter.

### 4.1 Inicialización

Al encender el dispositivo:

1. Se inicializan los periféricos.
2. Se configura el sensor de impacto.
3. Se inicializa el bus I²C.
4. Se detecta e inicializa el BMI160.
5. Se realiza la calibración correspondiente.
6. Se inicia el servicio BLE.
7. Se espera la conexión con la Raspberry Pi.

### 4.2 Preparación y READY

El putter verifica su alineación mediante el BMI160.

Cuando se cumplen las condiciones de alineación y temporización definidas en el firmware, el sistema entra en READY.

El comportamiento de READY incluye:

- Confirmación de alineación.
- Activación del LED integrado.
- Habilitación de la detección de impactos cuando el estado de juego lo permite.

Después de un impacto válido, se requiere una nueva preparación física antes de aceptar otro impacto.

---

## 5. Indicadores LED

### 5.1 LED RGB externo

| Color | Estado |
|---|---|
| Naranja | Inicialización del sensor |
| Verde | Anunciando BLE / esperando conexión |
| Azul | BLE conectado, putter no READY |
| Apagado | Putter READY |
| Rojo | Error |
| Morado | Pausa |

### 5.2 LED integrado

| Estado | LED |
|---|---|
| READY | Encendido |
| No READY | Apagado |
| Pausa | Apagado |
| Después de impacto | Apagado hasta nuevo READY |

Los indicadores son una referencia visual del estado operativo. Los mensajes del Monitor Serie permiten verificar el comportamiento real del firmware.

---

## 6. Comunicación BLE — Enlace C

El ESP32-C3 funciona como servidor GATT BLE.

La Raspberry Pi 5 funciona como cliente BLE y autoridad de la partida.

### 6.1 Identificación BLE

| Parámetro | Valor |
|---|---|
| Nombre BLE | `PG360-P01` |
| ID estable | `PG-P01` |
| Servicio | `81305922-097d-4aac-abfb-e718c7621463` |
| Característica RX | `cc1ac39d-c949-46c1-ba6e-66739d143d71` |
| Característica TX | `5c1c298e-6e25-4b91-996d-37167a4b1215` |

**RX:** recepción de órdenes desde Raspberry Pi.

**TX:** transmisión de eventos y respuestas hacia Raspberry Pi.

### 6.2 Estructura JSON

Los mensajes utilizan una estructura común:

```json
{
  "v": 1,
  "t": "TIPO_MENSAJE",
  "src": "pi",
  "boot": "34f90227",
  "seq": 100,
  "ms": 5000,
  "d": {}
}
```

| Campo | Descripción |
|---|---|
| v | Versión del protocolo |
| t | Tipo de mensaje |
| src | Origen del mensaje |
| boot | Identificador de arranque |
| seq | Número de secuencia |
| ms | Tiempo desde el inicio del emisor |
| d | Datos específicos del mensaje |

### 6.3 Mensajes principales

| Mensaje | Dirección | Función |
|---|---|---|
| INICIO | ESP32 → Pi | Notifica el inicio del dispositivo |
| GOLPE | ESP32 → Pi | Reporta un impacto válido |
| LATIDO | ESP32 → Pi | Supervisión del dispositivo |
| ERROR | ESP32 → Pi | Reporta una condición de error |
| DIAGNOSTICO | ESP32 → Pi | Información de diagnóstico |
| ESTADO_PUTTER | Pi → ESP32 | Actualiza el estado del putter |
| PING | Pi → ESP32 | Supervisa la comunicación |
| PRUEBA | Pi → ESP32 | Solicita diagnóstico |
| ACK | Ambos sentidos | Confirma recepción |
| NACK | Ambos sentidos | Rechaza un mensaje |

---

## 7. Fragmentación de mensajes BLE

Debido al tamaño limitado de los paquetes BLE, los mensajes JSON se transmiten mediante fragmentos.

### 7.1 Estructura del fragmento

Cada fragmento contiene una cabecera de cuatro bytes:

| Byte | Contenido |
|---|---|
| 0–1 | fid: identificador de transmisión, uint16 little-endian |
| 2 | idx: índice del fragmento |
| 3 | total: cantidad total de fragmentos |
| 4 en adelante | Datos del JSON |

Perfil de referencia:

- Máximo de 20 bytes por valor GATT.
- 16 bytes de contenido útil por fragmento.
- Máximo de 16 fragmentos.
- Máximo de 256 bytes por mensaje.

Cada mensaje debe reconstruirse completamente antes de procesarse como JSON.

### 7.2 Consideraciones

Los dos extremos deben verificar:

- Identificador de transmisión.
- Índice del fragmento.
- Cantidad total de fragmentos.
- Longitud recibida.
- Integridad y reconstrucción del mensaje.

No se debe asumir que un mensaje BLE completo llega en una sola escritura o notificación.

---

## 8. Estados de juego

La Raspberry Pi es responsable de establecer el estado autorizado del putter.

El ESP32 no controla el cronómetro ni las reglas de la partida.

### 8.1 REPOSO

```json
{
  "estado": "reposo",
  "rid": "",
  "arm": ""
}
```

Características:

- Putter desarmado.
- No transmite impactos.
- Espera la preparación de una nueva ronda.

### 8.2 RONDA_LISTA

```json
{
  "estado": "ronda_lista",
  "rid": "92435841faa80dbe",
  "arm": "f7dbe885"
}
```

Características:

- Se asigna un RID nuevo.
- Se asigna un ARM nuevo.
- Se habilita la ventana de detección.
- Espera el primer impacto válido.

### 8.3 CORRIENDO

```json
{
  "estado": "corriendo",
  "rid": "92435841faa80dbe",
  "arm": "f7dbe885"
}
```

Características:

- Mantiene el RID vigente.
- Conserva el ARM de la ventana activa.
- Permite reportar impactos válidos.

El paso de `ronda_lista` a `corriendo` conserva el mismo ARM.

### 8.4 PAUSA

```json
{
  "estado": "pausa",
  "rid": "92435841faa80dbe",
  "arm": ""
}
```

Características:

- Conserva el RID.
- Elimina el ARM activo.
- Desarma la detección de impactos.
- No transmite golpes durante la pausa.
- Indicador RGB morado.

Al reanudar, la Raspberry debe enviar un ARM nuevo y conservar el RID de la ronda.

### 8.5 FIN

```json
{
  "estado": "fin",
  "rid": "92435841faa80dbe",
  "arm": ""
}
```

Características:

- Conserva el RID.
- Elimina el ARM.
- Desarma la detección.
- No transmite impactos.
- Permanece en estado terminal hasta una nueva ronda.
- Debe continuar atendiendo los mensajes de supervisión BLE.

### 8.6 FALLA

```json
{
  "estado": "falla",
  "rid": "92435841faa80dbe",
  "arm": ""
}
```

Características:

- Putter desarmado.
- No transmite impactos.
- Requiere revisión y sincronización antes de iniciar otra ronda.

---

## 9. Reglas de armado y reanudación

El ARM identifica una ventana de detección de impactos.

Reglas:

1. Un ARM nuevo inicia una ventana nueva.
2. Una orden repetida con el mismo RID y ARM no debe reiniciar el contador.
3. El paso de `ronda_lista` a `corriendo` conserva el ARM.
4. La pausa elimina el ARM vigente.
5. La reanudación utiliza el mismo RID y un ARM nuevo.
6. El contador de impactos de la nueva ventana comienza en cero.
7. El estado `fin` es terminal para esa ronda.
8. No se deben aceptar impactos cuando el putter está desarmado.

---

## 10. Supervisión de comunicación

La Raspberry Pi envía mensajes PING para supervisar el enlace BLE.

Frecuencia de referencia:

```text
1 PING por segundo
```

El firmware dispone de una supervisión de tráfico válido. En la versión documentada se ha observado un timeout aproximado de 3.5 segundos sin tráfico válido.

Cuando ocurre una pérdida real de comunicación, el dispositivo debe evitar transmitir impactos sin autorización y gestionar el enlace conforme a la lógica de recuperación implementada.

**Importante:** un fragmento descartado no equivale a un mensaje válido. Si los fragmentos no se reconstruyen, puede activarse el timeout aunque exista actividad BLE.

---

## 11. Monitor Serie y diagnóstico

El Monitor Serie permite observar la comunicación y el estado interno del firmware.

Ejemplos de mensajes:

```text
RX JSON: {"v":1,"t":"PING",...}
```

Mensaje recibido correctamente.

```text
RONDA FINALIZADA: ESTADO TERMINAL
```

El ESP32 recibió y procesó el estado `fin`.

```text
ESTADO PI: fin
```

Estado de juego actualizado.

```text
RX FRAGMENTO DESCARTADO
```

Se descartó un fragmento durante la recepción BLE. Debe revisarse el ensamblado del mensaje.

```text
TIMEOUT: SIN TRAFICO VALIDO DE RASPBERRY
```

Se superó el tiempo permitido sin recibir tráfico válido.

```text
BLE DESCONECTADO
```

Se perdió la conexión BLE.

### 11.1 Diagnóstico de fallas

| Problema | Verificación |
|---|---|
| No detecta BMI160 | Revisar alimentación, SDA, SCL y dirección 0x68 |
| Falsos impactos | Revisar DO, GPIO1 y montaje del sensor |
| No conecta BLE | Revisar nombre, UUID y servicio cliente |
| Fragmento descartado | Revisar fid, idx, total y orden de transmisión |
| Timeout | Verificar PING, reconstrucción de JSON y conexión |
| No entra en READY | Revisar alineación, calibración y estado de juego |
| No rearma después de impacto | Verificar nueva alineación y ventana ARM |

---

## 12. Pruebas recomendadas

Antes de liberar una versión de firmware, realizar pruebas de:

- Inicialización del BMI160.
- Detección de impactos reales.
- Rechazo de vibraciones y falsos impactos.
- Alineación y entrada en READY.
- Conexión y desconexión BLE.
- Recepción de PING.
- Recepción de ESTADO_PUTTER.
- Transmisión y reconstrucción de mensajes fragmentados.
- ACK y NACK.
- Pausa y reanudación.
- Finalización de ronda.
- Inicio de una nueva ronda después de `fin`.
- Recuperación ante pérdida de comunicación.

Se recomienda registrar falsos positivos, falsos negativos, impactos duplicados y latencia de transmisión.

---

## 13. Limitaciones y notas de desarrollo

- Esta documentación corresponde a la configuración reportada de PUTT SENSOR v2.2.
- La medición de batería está excluida.
- La salida analógica AO del LM393 no se utiliza.
- El protocolo Enlace C requiere validación integral con el cliente Python de Raspberry Pi.
- La reconstrucción de fragmentos BLE debe verificarse en ambos extremos.
- La tolerancia de alineación y los tiempos internos deben consultarse en el firmware exacto que se encuentre instalado.
- No se considera certificada la precisión del detector ni la robustez del enlace hasta completar las pruebas físicas.

---

## 14. Historial de versiones

| Versión | Descripción |
|---|---|
| v2.0 | Base funcional de detección, alineación e indicadores |
| v2.2 | Integración del protocolo BLE Enlace C y estados de juego |

---

## 15. Identificación del proyecto

**Proyecto:** PUTTGOLF360°  
**Módulo:** PUTT SENSOR  
**Firmware documentado:** v2.2  
**Hardware:** ESP32-C3 Super Mini  
**Comunicación:** BLE — Enlace C  
**Nodo central:** Raspberry Pi 5

---

*PUTTGOLF360° — Sistema inteligente de entrenamiento y gestión de putting.*
