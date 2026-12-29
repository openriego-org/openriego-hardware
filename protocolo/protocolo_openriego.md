# Protocolo OpenRiego — LoRa, MQTT y base de datos

CMOS Electrónica · Camiri, Bolivia · Documento público

Este documento describe las interfaces entre los equipos de OpenRiego, para que cualquiera
pueda construir un satélite, un Gateway o un tablero compatible. Corresponde al payload
`OpenRiego_Payload_v2` (17 bytes) y al firmware del Gateway v2.2.0.

---

## 1. Radio LoRa

| Parámetro | Valor |
| --- | --- |
| Módulo | EBYTE E32-433T30D (433 MHz, 30 dBm) |
| Modo | Punto fijo (transmisión dirigida por dirección y canal) |
| Canal | 23 (0x17) |
| Velocidad en el aire | 2,4 kbps, FEC activado |
| UART | 9600 bps, 8N1 |
| Dirección del Gateway | 0x0000 |
| Dirección de los satélites | 0x0001 |

La configuración se graba en el módulo antes de instalarlo; los firmwares no escriben sus
registros. Comando para el satélite: `C0 00 01 1A 17 C4`.

---

## 2. Trama satélite → Gateway

```
[0x00][0x00][0x17]  +  17 bytes de payload
 dirección y canal del Gateway (los consume el E32)
```

Todos los campos son little-endian, en una estructura empaquetada sin relleno.

| Byte | Campo | Tipo | Contenido |
| --- | --- | --- | --- |
| 0 | `device_id` | uint8 | Identificador del satélite, 1–99 |
| 1 | `hum1_percent` | uint8 | Humedad de suelo 0–100 %, ya calibrada en el satélite |
| 2 | `hum3_adc` | uint16 | 16 bits altos del lux |
| 4 | `battery_adc` | uint16 | Batería, código ADC crudo (0,1875 mV por cuenta) |
| 6 | `battery_mv` | uint16 | Batería, mV |
| 8 | `temperature_x10` | int16 | Temperatura de suelo, °C × 10, con signo (−55…150 °C) |
| 10 | `solar_lux` | uint16 | 16 bits bajos del lux |
| 12 | `sequence` | uint16 | Contador de tramas; vuelve a 0 al encender el satélite |
| 14 | `data_quality` | uint8 | Máscara de lecturas válidas (sección 4) |
| 15 | `sensor_status` | uint8 | Máscara de sensores presentes y banderas (sección 4) |
| 16 | `tx_intentos` | uint8 | Intentos que necesitó el ciclo anterior (1–3; 0 = primer arranque) |

**Lux de 32 bits.** A pleno sol el BH1750 supera los 65 535 lux, así que el valor viaja
partido en dos campos que **no son contiguos**:

```
lux = solar_lux | (hum3_adc << 16)
```

---

## 3. Confirmación (ACK) y reintentos

El Gateway responde a cada trama con 4 bytes, precedidos por la dirección del satélite:

```
[0x00][0x01][0x17]  +  [0xAC][device_id][seq_lo][seq_hi]
```

El satélite acepta el ACK si el primer byte es 0xAC y coinciden `device_id` y `sequence`.

- Espera el ACK durante 2 s.
- Sin ACK, espera un tiempo aleatorio de 3 a 8 s y reintenta.
- Hace como máximo 3 intentos por ciclo y vuelve a dormir.
- Ciclo por defecto: 30 minutos, configurable de 5 a 120 por satélite.

El Gateway detecta duplicados con una ventana de tiempo, no solo con el contador, porque
un satélite que se reinicia vuelve a contar desde 0.

---

## 4. Máscaras de calidad

**Bits 0 a 4:** en `sensor_status` significan "el sensor respondió"; en `data_quality`,
"respondió y el valor está en rango". Siempre se cumple que `data_quality` ⊆
`sensor_status`. **Un valor cuyo bit falta en `data_quality` no es una lectura** y no se
debe usar.

| Bit | Valor | Sensor |
| --- | --- | --- |
| 0 | 1 | Humedad de suelo |
| 1 | 2 | Batería |
| 2 | 4 | Sin uso (siempre 0) |
| 3 | 8 | Temperatura de suelo |
| 4 | 16 | Luz (lux de 32 bits completo) |

**Bits 5 a 7:** solo en `sensor_status`.

| Bit | Valor | Significado |
| --- | --- | --- |
| 5 | 32 | 1 = el ADC ADS1115 no responde (polaridad invertida: 1 es falla) |
| 6 | 64 | 1 = el satélite tiene calibración propia |
| 7 | 128 | 1 = primera trama después de encender o reiniciar |

Ejemplo: `data_quality = 27` (bits 0, 1, 3 y 4) indica humedad, batería, temperatura y
luz válidas.

---

## 5. MQTT

QoS 0, JSON con claves cortas. Los mensajes del satélite se publican uno por cada trama
LoRa recibida.

| Tópico | Sentido | Retenido |
| --- | --- | --- |
| `openriego/sat/<id>/meteo` | Gateway → servidor | No |
| `openriego/sat/<id>/pid` | Gateway → servidor | No |
| `openriego/gw/<sitio>/estado` | Gateway → servidor | Sí |
| `openriego/gw/<sitio>/riego` | Gateway → servidor | No |
| `openriego/meteo/externa` | Servidor → Gateway | — |

`<id>` es el `device_id` del satélite. `<sitio>` es el nombre configurado en el Gateway.

### 5.1 `meteo`

Raíz: `ts` (hora del Gateway, solo diagnóstico) y `seq` (`sequence` del satélite).

| Clave | Contenido |
| --- | --- |
| `s.h1` | Humedad de suelo, %. `null` sin lectura válida |
| `s.ts_c` | Temperatura de suelo, °C. `null` sin lectura válida |
| `s.lx` | Luz, lux. `null` sin lectura válida |
| `s.bv` | Batería, V |
| `s.dq` / `s.ss` | Máscaras de la sección 4 |
| `s.tx` | Intentos del ciclo anterior |
| `a.t` / `a.h` / `a.p` | Temperatura (°C), humedad (%) y presión absoluta (hPa) del aire, medidas en el Gateway |
| `a.pr` | Punto de rocío, °C |
| `a.rad` / `a.rad_src` | Radiación solar estimada (W/m²) y satélite que la midió |
| `a.hi` | Índice de calor, °C |

Los campos `a.*` son `null` si el Gateway no tiene el sensor correspondiente.

### 5.2 `pid`

| Clave | Contenido |
| --- | --- |
| `p.hp` | Humedad usada por el PID, % |
| `p.spb` / `p.sp` | Setpoint base y setpoint final de Trinity, % |
| `p.e` | Error (setpoint − humedad) |
| `p.kpe` / `p.kie` | Ganancias efectivas |
| `p.fkp` / `p.fki` | Factores aplicados a las ganancias |
| `p.out` / `p.i` / `p.dt` | Salida del PID (0–100), integral y paso de tiempo (s) |
| `p.db` / `p.d` | Duración base y final, min |
| `p.fer` / `p.fet` / `p.fal` | Factores por magnitud del error, evapotranspiración y alerta |
| `p.col` | Estado: 0 verde (sin necesidad), 1 amarillo, 2 rojo (regando), 3 azul (helada ambiente), 4 morado (bloqueado) |
| `p.inh` | `true` si una alerta impidió iniciar el riego |
| `p.alr` | Código de alerta que actuó, o `""` |

Con `p.alr = "SV"` el satélite llegó sin humedad válida: el PID no riega esa zona y
`hp`, `e` y `dt` llegan en `null`.

### 5.3 `estado`

Se publica al conectar (`ev = "arranque"` o `"reconexion"`) y al guardar la configuración
(`ev = "config"`). Lleva versión y compilación del firmware (`fw`, `build`), causa del
último reinicio (`rst`), segundos encendido (`up`), hardware presente (`hw.bme`, `hw.rtc`,
`hw.sd`), la configuración de las 8 zonas (`z`) y los perfiles de satélite (`sat`).

### 5.4 `riego`

Un mensaje por riego, al cerrarse la válvula.

| Clave | Contenido |
| --- | --- |
| `z` / `sat` | Zona (1–8) y satélite asignado |
| `o` | Origen: `auto`, `confirmado`, `manual`, `api` o `directo` |
| `m` | Motivo del cierre: `completo`, `cancelado`, `apagado`, `fallo` o `directo` |
| `dp` / `dr` | Duración programada y real, s |
| `kc` / `fd` / `dpid` | Coeficiente de cultivo, factor del sector (%) y duración sugerida por el PID (min) |

### 5.5 `meteo/externa` (servidor → Gateway)

```json
{ "ts": 0,
  "a": [ { "c": "H1", "t": 0 } ],
  "p": [ { "d": 0, "tn": 0, "tx": 0, "ll": 0, "pl": 0, "v": 0, "et": 3.9 } ],
  "f": { "h48": 0, "l24": 0, "v": 0, "g": 0 } }
```

- `a`: hasta 8 alertas, con código (`c`) y horas (`t`). Códigos: V0, V1, V2, T0, L0, L1,
  L2, H0, H1, H2, G0.
- `p`: pronóstico de hasta 3 días: temperatura mínima y máxima, lluvia (mm),
  probabilidad de lluvia (%), viento (km/h) y ET₀ (mm/día).
- `f`: banderas de helada en 48 h, lluvia en 24 h, viento fuerte y granizo.

El Gateway descarta un mensaje sin pronóstico. Sin este mensaje, sigue regando con sus
datos locales.

---

## 6. Base de datos

El servidor guarda los mensajes en SQLite. Cada fila lleva `ts` (epoch UTC, reloj del
servidor).

| Tabla | Contenido |
| --- | --- |
| `telemetria_satelite` | Cada mensaje `meteo`, con datos de la estación meteorológica local |
| `decision_pid` | Cada mensaje `pid` |
| `estado_gateway` | Cada mensaje `estado` |
| `riego_ejecutado` | Cada mensaje `riego` |

`telemetria_satelite` y `decision_pid` se cruzan por `device_id`, `sequence` y cercanía de
`ts`: así cada riego se rastrea hasta la medición que lo originó.
