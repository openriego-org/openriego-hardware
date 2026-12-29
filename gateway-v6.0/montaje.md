# Gateway OpenRiego PCB v6.0 — Montaje y reparación

CMOS Electrónica · Camiri, Bolivia · Licencia CERN-OHL-S v2

La placa es de 2 capas, 140 × 75 mm, con componentes pasantes y un solo regulador SMD
(U5, SOT-223). Todos los módulos van enchufados en zócalos: se cambian sin soldar.

Fijación: la placa trae dos agujeros M3 en el borde superior. Los del borde inferior se
mecanizan en el armado, alineados con los separadores del módulo de relés.

Lista de materiales: `bom_gateway_v6.0.csv`. Esquema: `esquema_gateway_v6.0.pdf`.

---

## 1. Antes de soldar: orientación de D1

D1 (1N4148) alimenta el anillo de LED. Montado al revés, el anillo queda sin
alimentación.

- **Con los Gerber de esta carpeta:** la serigrafía es correcta. Banda hacia la marca
  "K", junto al **pad redondo** (lado de J10).
- **En placas v6.0 fabricadas antes de noviembre de 2026:** la banda está impresa del lado
  equivocado. Montar D1 con la banda hacia el pad redondo, al revés de lo impreso.
- La vista 3D (`imagenes/`) dibuja el diodo con la franja del lado opuesto: guiarse por
  la serigrafía, no por la imagen.
- Verificación con la placa energizada: entre J10.1 y GND tiene que haber **≈ 4,3 V**.
  Si da cerca de 0 V, D1 está al revés.

D2 (TVS de la entrada) se monta **siguiendo la serigrafía**. Si todavía no lo
conseguiste, dejá su lugar vacío: la placa funciona, pero la entrada de 5 V queda sin esa
protección. Revisá dos veces la polaridad en J1 antes de dar energía y montalo cuando lo
tengas.

D3, D4 y D5 son zeners de 3,3 V y **sí tienen polaridad**: banda (cátodo) hacia la señal (pad 1), ánodo a
GND (pad 2). Al revés, dejan la línea en ~0,7 V.

---

## 2. Orden de montaje

1. Resistencias y diodos (D1 según la fe de erratas).
2. U5 (AMS1117-3.3). Necesita la superficie de cobre del tab bien soldada: disipa
   hasta 1,2 W en los picos de transmisión del E32.
3. Capacitores cerámicos y luego electrolíticos, respetando la polaridad.
4. F1 (PTC).
5. Zócalos: dos tiras torneadas de 19 pines para el ESP32 (filas a 25,4 mm) y tiras
   hembra para U2, U3 y U4.
6. Tiras macho J2, J3, J4, J7, J10, J11 y borneras J1 y J6.

---

## 3. Módulos

| Ref | Módulo | Detalle |
| --- | --- | --- |
| U1 | ESP32 DevKitC 38 pines | Enchufado en los zócalos torneados |
| U2 | HW-400 (PCF8574T) | Dirección I²C 0x20: A0, A1 y A2 a GND |
| U3 | RTC DS3231 | Con pila CR2032 |
| U4 | MicroSD SPI | Opcional, para registro |

El HW-400, el DS3231 y el BME280 traen sus propias resistencias del bus I²C. **No
reemplazarlos por otro modelo sin verificar el bus.**

---

## 4. Conexiones al resto del equipo

| Conector | Va a | Señales |
| --- | --- | --- |
| J1 | Fuente MeanWell S-25-5 | 5 VDC. Entrada polarizada, con PTC y TVS |
| J2 | Radio E32-433T30D | 3V3 (de U5), GND, TXD, RXD, AUX |
| J3 | BME280 en abrigo | I²C, cable de hasta 1 m |
| J4 | Módulo de 8 relés Songle | GND, IN1…IN8, VCC |
| J6 | Módulo 2× SSR | Bomba (IO25) y transformador (IO33) |
| J7 | Pulsador NC | Entrada de emergencia (IO39) |
| J10 | Anillo WS2812 de 7 LED | Alimentación por D1, datos, GND |
| J11 | Expansión | Reservado |

**Lógica de salidas: todo LOW = encendido**, válvulas, bomba y transformador. Al
arrancar, el expansor queda en 0xFF (todas las válvulas cerradas) y R5/R6 mantienen
bomba y transformador apagados.

| Zona | PCF8574T | J4 | Relé |
| --- | --- | --- | --- |
| 1 | P0 | IN1 | 1 |
| 2 | P1 | IN2 | 2 |
| 3 | P2 | IN3 | 3 |
| 4 | P3 | IN4 | 4 |
| 5 | P4 | IN5 | 5 |
| 6 | P5 | IN6 | 6 |
| 7 | P6 | IN7 | 7 |
| 8 | P7 | IN8 | 8 |

**Radio E32:** los pines M0 y M1 se fijan con jumpers junto al módulo. No pueden quedar
al aire. U5 alimenta solo al E32: no conectar otra carga a ese 3,3 V.

**Emergencia:** la entrada J7 está cableada en la placa, pero el firmware actual todavía
no la lee. La parada se hace desde el portal web del Gateway.

---

## 5. Reparación

Como todos los módulos van enchufados, la mayoría de las fallas se resuelven cambiando
un módulo.

| Síntoma | Qué revisar |
| --- | --- |
| Anillo de LED apagado | D1 invertido: medir J10.1 (≈ 4,3 V) |
| No abre ninguna válvula | Módulo HW-400 y su dirección (0x20); alimentación del módulo de relés |
| Una sola zona no abre | Relé de esa zona y su cableado; probar desde el riego manual del portal |
| No recibe a los satélites | Antena y pigtail; jumpers M0/M1 del E32; tensión en J2 |
| Fecha y hora perdidas al reiniciar | Pila CR2032 del DS3231 |
| Reinicios al transmitir | Soldadura del tab de U5 y C2 (reserva del E32) |

### Fallas conocidas en sensores del satélite

- **Luxómetro BH1750 que falla en bloques de horas:** se produce por barniz o resina sin
  curar sobre el módulo, que deja una fuga eléctrica. Encapsular solo con material ya
  curado.
