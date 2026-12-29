# OpenRiego — Hardware abierto

CMOS Electrónica · Camiri, Santa Cruz, Bolivia · www.openriego.com

OpenRiego es un sistema de riego autónomo: satélites de suelo envían sus mediciones por
LoRa a un Gateway que decide y maneja hasta 8 zonas de riego, sin depender de internet.

Esta carpeta contiene lo necesario para **fabricar y reparar** el hardware: esquemas,
listas de materiales, archivos de fabricación y el protocolo de comunicación.

---

## Contenido

| Carpeta | Archivo | Qué es |
| --- | --- | --- |
| `gateway-v6.0/` | `esquema_gateway_v6.0.pdf` | Esquema completo, 6 hojas |
| | `bom_gateway_v6.0.csv` | Lista de materiales: placa, zócalos y módulos |
| | `montaje.md` | Montaje, conexiones y reparación |
| | `armado_ilustrado_gateway_v6.0.pdf` | Armado paso a paso en historieta, para talleres y principiantes. Ilustración orientativa: para ubicar las piezas, usar `montaje.md` y la imagen de la placa |
| | `gerbers/` | Archivos de fabricación de la placa (Gerber y taladros) |
| | `netlist_gateway_v6.0.net` | Netlist de KiCad 9 |
| | `imagenes/` | Vista 3D de la placa |
| | `kicad/` | Proyecto fuente de KiCad 9 (esquemas, placa y librerías propias) |
| `protocolo/` | `protocolo_openriego.md` | Trama LoRa, MQTT y base de datos |

El esquema, la placa y los materiales del satélite se publicarán en esta carpeta cuando
esté lista su nueva versión de PCB.

---

## Nota sobre D1: placas fabricadas antes de noviembre de 2026

En los Gerber de esta carpeta la serigrafía de D1 (1N4148) es correcta: se monta con la
banda hacia la marca "K", junto al pad redondo (lado de J10).

En las placas v6.0 fabricadas antes, la banda está impresa del lado equivocado: en esas
placas, montar D1 al revés de lo impreso. Detalle en `gateway-v6.0/montaje.md`.

---

## Qué es abierto y qué no

| Parte | Condición |
| --- | --- |
| Placa del Gateway | Abierta, licencia CERN-OHL-S v2 |
| Placa del satélite | Se publicará con la misma licencia |
| Protocolo LoRa, MQTT y base de datos | Público: se puede implementar sin pedir permiso |
| Firmware del Gateway y del satélite, flujos de Node-RED y herramientas | No incluidos; se acuerdan con CMOS Electrónica |

Para el firmware o una instalación, escribir a CMOS Electrónica desde www.openriego.com.

---

## Fabricar la placa

- 2 capas, 140 × 75 mm, componentes pasantes y un regulador SOT-223.
- Los Gerber de `gerbers/` se envían tal cual a cualquier fabricante de PCB.
- Los módulos (ESP32, expansor, reloj, radio, relés, fuente) se compran hechos: ver la BOM.

Versión del paquete: Gateway PCB v6.0 · payload LoRa v2 (17 bytes) · noviembre de 2026.

---

## Correcciones de diciembre de 2026

Si descargaste una copia anterior de estos archivos, revisá esto antes de soldar:

- **D3, D4 y D5** son zeners de 3,3 V con polaridad: banda (cátodo) hacia la señal (pad 1),
  ánodo a GND (pad 2). La versión anterior indicaba que no tenían polaridad.
- **D2** puede quedar sin montar hasta conseguirlo; sin él, la entrada de 5 V no tiene esa
  protección.

Los modelos 3D propios de los módulos y las borneras no están incluidos. KiCad avisa que
faltan al abrir la vista 3D; no afecta al esquema, a la placa ni a la fabricación.
