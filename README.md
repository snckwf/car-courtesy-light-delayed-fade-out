# Car courtesy light with delayed switch-off and fade-out

> 📖 **Full article with schematic, photos and step-by-step explanations (in Italian):**  
> **[Car courtesy light with delayed switch-off and fade-out – www.emgi.it](https://www.emgi.it/2026/10/05/luci-cortesia-auto-spegnimento-ritardato/)**
>
> More electronics, Arduino, ESP32, Home Assistant and 3D printing projects at **[www.emgi.it](https://www.emgi.it)**

![Car courtesy light with delayed switch-off and fade-out](images/cover-3d.jpg)

You get in the car, close the door and the dome light goes off instantly: exactly when you need to find the ignition, fasten your seat belt or look for something on the dashboard. With **two transistors, two resistors, a diode and a capacitor** you get a delayed switch-off: after the door is closed the light stays on and **fades out gradually**, going completely dark after about **10 seconds**. The circuit connects with just two wires and draws no current at rest.

TR1 (PNP) and TR2 (power NPN) form a **complementary Darlington pair**: TR1's collector drives TR2's base, and TR2 is wired **in parallel with the door switch**. While TR2 conducts, the lamp behaves as if the door were still open.

## Parts and cost

| Ref. | Component | Approx. price |
|---|---|---|
| R1 | 10 kΩ 1/4 W resistor | €0.05 |
| R2 | 1 kΩ 1/4 W resistor | €0.05 |
| C1 | 100 µF 25 V electrolytic | €0.20 |
| DS1 | 1N4007 diode | €0.10 |
| TR1 | BC557B (PNP) – a BC327 also works | €0.15 |
| TR2 | TIP41C (NPN, TO-220) – or TIP33C for more headroom | €0.50 (TIP33C €1.50–3) |
| — | 2-way screw terminal, 5 mm pitch | €0.30 |
| — | Perfboard ~5 × 7 cm (a small piece is enough) | €0.50–1 |
| — | M3 screw + nut, heat-shrink tubing | €0.10 |
|  | **Total** | **about €2–5** |

For a normal dome light (5–10 W, i.e. 0.4–0.8 A) the **TIP41C** is more than enough and needs no heatsink. If the same line feeds several lights (cabin, vanity mirrors, boot) and the current exceeds 1.5–2 A, use a **TIP33C** fixed to a small heatsink.

## Wiring

![Schematic](schematic/courtesy_light_schematic.png)

TR1 (PNP) and TR2 (power NPN) form a **complementary Darlington pair**: TR1's collector drives TR2's base, and TR2 is wired **in parallel with the door switch**. While TR2 conducts, the lamp behaves as if the door were still open.

### Assembly on perfboard (about 3 × 4 cm), from the lowest to the tallest part

1. **R1 and R2**.
2. **DS1** with the cathode band facing point **A** (the wire going to the lamp).
3. **C1** observing polarity: **+** towards R1/R2, **−** to ground.
4. **TR1 (BC557B)** — flat side facing you, leads down, from the left: **C – B – E**.
5. Two-way **screw terminal** for wires A and B.
6. **TR2 (TIP41C)** — printed side facing you, leads down, from the left: **B – C – E**. Bend the leads into an "L" 5 mm from the body and secure it with an M3 screw and nut.

Always check the datasheet of the transistors you actually have: some equivalents have a different pinout.

### Connecting it in the car

| Terminal | Connect to |
|---|---|
| **B** | chassis ground (a clean bare-metal point) |
| **A** | the wire between the door switch and the dome lamp (the one that goes to ground when the door is open) |

- ⚠️ **Swapping A and B damages the transistors.** Measure with a multimeter before connecting: with the door **closed** wire A must read about **+12 V** to ground, with the door **open** **0 V**.
- Bench test: 12 V power supply, a 5 W bulb and a push button in place of the door switch. When you release the button the bulb must stay on and fade out slowly.
- Insulate the solder joints with heat-shrink tubing and keep the board away from metal parts.

## Breadboard

![Breadboard layout of the bench test](images/luci_cortesia_auto_breadboard.png)

*Bench test layout: a pushbutton replaces the door switch and a 12 V 5 W bulb replaces the dome light. Created with Fritzing.*

## Repository contents

| Path | Description |
|---|---|
| `schematic/courtesy_light_schematic.svg` | Schematic (vector) |
| `schematic/courtesy_light_schematic.png` | Schematic (image) |
| `simulation/courtesy_light.circuitjs.txt` | Circuit for the CircuitJS simulator |
| `images/` | Photos and images |

## How to use it

1. The schematic is in [`schematic/`](schematic) (SVG and PNG).
2. Import [`simulation/courtesy_light.circuitjs.txt`](simulation) into [CircuitJS](https://www.falstad.com/circuit/circuitjs.html) via *File → Import From Text* to simulate the circuit; click the door switch to open/close it.
3. Parts, perfboard assembly and car installation are explained step by step in the article.

Wiring diagram, details and troubleshooting: **[article on www.emgi.it](https://www.emgi.it/2026/10/05/luci-cortesia-auto-spegnimento-ritardato/)** (in Italian).

## License

- Schematics, simulation and images: [CC BY-SA 4.0](LICENSE)

---

**Author:** Massimiliano Sandrin – **[eMGi.it](https://www.emgi.it)** · Questions and comments below the [article on the website](https://www.emgi.it/2026/10/05/luci-cortesia-auto-spegnimento-ritardato/).
