# christmas-ornamentF
PCB
# Christmas ornament: LED chaser en forma de hoja

![Vista 3D de la placa](3d.png)

Adorno navideño en forma de hoja de arce hecho con una PCB. Enciende 10 LEDs uno tras otro (un "LED chaser") y la velocidad se ajusta con un potenciómetro. **No usa microcontrolador**: todo el efecto lo hacen un temporizador 555 y un contador CD4017.

## Para qué sirve

Es una decoración que se cuelga de un árbol, una ventana o un llavero (tiene un agujero en el tallo). También sirve como proyecto de práctica para aprender KiCad, el modo astable del 555 y cómo un contador décadico reparte señales a varias salidas.

## Cómo funciona

1. **NE555P en modo astable.** Genera un tren de pulsos continuo (la señal `CLK`). La frecuencia depende de R1 (1 kΩ), del potenciómetro RV1 (100 kΩ) y del condensador C1 (10 µF): `f ≈ 1,44 / ((R1 + 2·RV1) · C1)`. Girando el potenciómetro cambia la velocidad. C2 (10 nF) estabiliza el pin de control.
2. **CD4017 (contador de décadas).** Cada pulso de `CLK` activa la salida siguiente, de `Q0` a `Q9`, y después vuelve a `Q0`.
3. **10 LEDs.** Cada salida `Q` alimenta un LED (D1 a D10). Como solo uno está encendido a la vez, los 10 cátodos comparten una única resistencia de 470 Ω (R2) hacia GND.
4. **Alimentación.** Se conecta a 5 V por el conector J1 (pin 1 = +5 V, pin 2 = GND).

### Conexiones principales

| Señal | Conecta |
|---|---|
| `+5V` | J1·1, U1·4 y U1·8, U2·16, R1 |
| `GND` | J1·2, U1·1, C1 (−), C2, U2·8, U2·13 y U2·15, R2 |
| `THRES/TRIG` | U1·2 y U1·6, RV1·2 y RV1·3, C1 (+) |
| `DISCH` | U1·7, R1, RV1·1 |
| `CONT` | U1·5, C2 |
| `CLK` | U1·3 → U2·14 |

Salidas del CD4017: Q0→D1, Q1→D2, Q2→D3, Q3→D4, Q4→D5, Q5→D6, Q6→D7, Q7→D8, Q8→D9, Q9→D10.

## Especificaciones de la placa

| Dato | Valor |
|---|---|
| Capas | 2 |
| Tamaño | 94,62 × 83,38 mm |
| Material y grosor | FR-4, 1,6 mm |
| Diseñada en | KiCad 10 |
| Componentes | Todos de agujero pasante, se sueldan a mano |
| Personalización | Contorno con forma de hoja, texto y dibujo en la serigrafía, agujero para colgar |

## Esquemático y PCB

![Esquemático](schematic.PNG)

![PCB](pcb.PNG)

## Lista de materiales (BOM)

Precios de referencia en USD para 1 unidad (los LEDs, al precio de 10 unidades). Pueden cambiar.

| Ref. | Pieza | Cant. | Precio unit. | Subtotal | Fuente |
|---|---|---|---|---|---|
| U1 | NE555P (temporizador, DIP-8) | 1 | 0,51 | 0,51 | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/NE555P/277057) |
| U2 | CD4017BE (contador, DIP-16) | 1 | 1,27 | 1,27 | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/CD4017BE/67253) |
| D1 a D10 | LED rojo de 5 mm, Cree C503B-RAN-CA0C0AA2 | 10 | 0,194 | 1,94 | [DigiKey](https://www.digikey.com/en/products/detail/cree-led/C503B-RAN-CA0C0AA2/6561761) |
| R1 | Resistencia 1 kΩ, 1/4 W, Yageo CFR-25JB-52-1K | 1 | 0,10 | 0,10 | [DigiKey](https://www.digikey.com/en/products/detail/yageo/CFR-25JB-52-1K/96) |
| R2 | Resistencia 470 Ω, 1/4 W, Stackpole RNF14FTD470R | 1 | 0,10 | 0,10 | [DigiKey](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RNF14FTD470R/1682287) |
| RV1 | Potenciómetro trimmer 100 kΩ, ACP CA6H 100K | 1 | 0,29 | 0,29 | [X-On](https://www.xonelec.com/mpn/acp/ca6h100k) (mínimo 10 unidades) |
| C1 | Condensador electrolítico 10 µF, 25 V, Panasonic ECA-1EM100 | 1 | 0,23 | 0,23 | [DigiKey](https://www.digikey.com/en/products/detail/panasonic-electronic-components/ECA-1EM100/245007) |
| C2 | Condensador cerámico 10 nF, Vishay K103K10X7RH5TH5 | 1 | 0,23 | 0,23 | [DigiKey](https://www.digikey.com/en/products/detail/vishay-beyschlag-draloric-bc-components/K103K10X7RH5TH5/14558507) |
| J1 | Conector hembra 1×2, paso de 2,54 mm | 1 | 0,24 | 0,24 | [DigiKey](https://www.digikey.com/en/products/filter/rectangular-connectors/headers-receptacles-female-sockets/315) |
| | **Total de componentes** | | | **4,91** | |

## Costo de fabricación (JLCPCB)

5 placas, 2 capas, FR-4 de 1,6 mm, sin ensamblaje (PCBA): **2,00 USD**, sin incluir el envío.

![Cotización en JLCPCB](Precio.PNG)

**Costo total aproximado: 4,91 USD de componentes + 2,00 USD de placas = 6,91 USD** (con 5 placas, de las que solo se usa una junto con un juego de componentes).

## Cómo se hizo

- Esquemático y PCB en KiCad 10, siguiendo la guía de Hack Club Advent (Día 6) de Taran the Idiot, adaptada del proyecto "blinky" de Blueprint.
- Huella del CD4017 importada de Ultra Librarian (`mis_huellas.pretty/N16.kicad_mod`).
- Contorno con forma de hoja de arce importado desde un DXF (escala 0,8), con un agujero para colgarlo en el tallo.
- Serigrafía personalizada: texto "Feliz Navidad Frikis!" y un dibujo convertido con el conversor de imágenes de KiCad.
- Comprobaciones: ERC sin errores y DRC con 0 infracciones, 0 sin conectar y 0 avisos.
- Gerbers y taladros generados con KiCad y comprimidos en un `.zip`.

## Archivos del repositorio

| Archivo | Contenido |
|---|---|
| `christmas-ornament.kicad_pro` | Proyecto de KiCad |
| `christmas-ornament.kicad_sch` | Esquemático |
| `christmas-ornament.kicad_pcb` | Diseño de la PCB |
| `christmas-ornament-gerbers.zip` | Archivos Gerber y de taladros para fabricar |
| `mis_huellas.pretty/` | Huella personalizada del CD4017 (importada de Ultra Librarian) |

Para abrir el proyecto en KiCad, añade la carpeta `mis_huellas.pretty` en *Preferencias → Gestionar bibliotecas de huellas*, o la huella del U2 aparecerá sin asignar.

## Montaje

1. Suelda primero las resistencias y el condensador cerámico, luego los LEDs, el potenciómetro y el conector.
2. Respeta la polaridad: el **condensador C1** (la patita larga es +) y los **LEDs** (el lado plano del encapsulado es el cátodo).
3. Se recomienda usar zócalos DIP para el 555 y el CD4017.
4. Aliméntalo con 5 V y gira el potenciómetro para cambiar la velocidad.