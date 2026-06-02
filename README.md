# NOR Gate

A NOR gate outputs `1` **only when both inputs are `0`**. It is the inverse of OR
(`Y = A + B` with the result inverted), and is one of the two *universal* gates: any
logic circuit can be built from NOR gates alone.

### Symbol

The OR shape with a **bubble** on the output (the bubble = inversion).

<img src="images/symbol.png" width="400">

### Truth table

| `A` | `B` | `Y` |
|:---:|:---:|:---:|
| 0 | 0 | **1** |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

`Y = A NOR B = NOT(A OR B)`

---

## What `0` and `1` really mean

`0` is **not** an empty wire; it is the output **actively connected to ground (0 V)**
through a conducting transistor. `1` is the output connected to **+5 V**. A wire connected
to *nothing* is a separate, undefined **floating** state, which we always avoid.

---

## How it is built

Two NPN transistors in **parallel**: their collectors are tied together and share a single
pull-up resistor `R_C` to `+5 V`; both emitters go to ground; each input drives one base
through its own base resistor. The output is the common collector.

<img src="images/circuit.png" width="820">

How it works: **either** transistor that turns on drags the output down:

- **A or B is `1`:** that transistor turns ON and **pulls the output to ground** → `0`.
- **Both `0`:** both transistors OFF, so `R_C` **pulls the output up to +5 V** → `1`.

This "parallel transistors" structure is the natural gate of resistor-transistor logic, which
is why NOR is so fundamental: `Y = NOT(A OR B)`.

---

## Building it on a breadboard

Two transistors in parallel. Identify each 2N3904's legs with the pinout (flat face toward you, legs down, **E B C** left to right), then wire as in the pin-labeled schematic above.

<img src="images/pinout.png" width="300">

The wiring picture below is the same circuit drawn the way the parts physically sit on the board (each TO-92 package with its legs pointing down), so each leg maps straight to where its wire goes:

<img src="images/wiring.png" width="640">

Connect each 2N3904 as follows:

| Transistor | E (emitter) | B (base) | C (collector) |
|:-----------|:------------|:---------|:--------------|
| **Q1** | GND | through R_B1 (10 kΩ) to Input A | joined to Q2's collector |
| **Q2** | GND | through R_B2 (10 kΩ) to Input B | joined to Q1's collector |

The two collectors meet at **one common node**, which goes through the single R_C (1 kΩ) to +5 V and is also the Output Y.

Reminder: `+5 V` and `GND` are **nodes** (named connections), not physical positions, so the +5 V rail can be the top or the bottom rail of your board. If a result is wrong, the usual cause is a transistor's legs in the wrong holes, so re-check **E B C** against the pinout.

Quick test: Output is +5 V only when both inputs are GND; any input at +5 V pulls the output to GND.

---

## Components

### Transistors: 2N3904  (×2: Q1, Q2)

- **Type:** **NPN** *bipolar junction transistor* (BJT), a current-controlled switch: a
  small current into the **base** lets a much larger current flow from **collector** to
  **emitter**. Here each transistor is used fully on/off, as a switch.
- **Package:** TO-92 (small black half-cylinder of plastic with 3 legs).
- **Pinout:** hold it with the **flat face toward you and the legs pointing down**, and the pins
  are **E, B, C** (Emitter, Base, Collector) from left to right.
- **Key ratings:** V_CE ≈ **40 V** max, I_C ≈ **200 mA** max, current gain *hFE* ≈ **100–300**.
- **Why NPN (not PNP)?** The emitters sit at **ground**, so a HIGH (+5 V) on either base
  turns that transistor ON and drags the shared output **down to ground**. A PNP works
  upside-down (emitter at +5 V, on when the base is LOW) and would need the circuit re-wired.
- **Substitutes:** 2N2222, PN2222, BC547, or any general-purpose NPN. **Re-check the pinout.**

### Resistors

| Ref | Value | Job |
|:---:|:-----:|:----|
| R_B1, R_B2 | **10 kΩ** | **Base resistors**, one per input; limit base current while switching the transistor fully on. |
| R_C | **1 kΩ**  | **Shared collector pull-up**, provides the HIGH (+5 V) level; either transistor can pull the output low through it. |

### Power

- A **+5 V** supply rail and a common **GND** (0 V) reference.

---

## Standards and references

**Gate symbol.** The distinctive-shape symbol follows the ANSI/IEEE standard for logic graphic symbols:

- IEEE Std 91-1984 and 91a-1991, *Graphic Symbols for Logic Functions* ([standards.ieee.org](https://standards.ieee.org/ieee/91_91a/241/)). The distinctive shapes originate from US MIL-STD-806; the international equivalent is IEC 60617-12.
- Free explainer: Texas Instruments, *Overview of IEEE Standard 91-1984* (PDF) ([ti.com](https://www.ti.com/lit/ml/sdyz001a/sdyz001a.pdf)).
- Symbols and truth tables overview: *Logic gate*, Wikipedia ([wikipedia.org](https://en.wikipedia.org/wiki/Logic_gate)).

**Transistor circuit.** This NOR gate is the multi-transistor RTL NOR: two transistors in parallel sharing one collector pull-up resistor (parallel = OR, and the pull-up output inverts it to NOR). It follows standard transistor switch logic / RTL:

- *Resistor-Transistor Logic (RTL)*, Wikipedia ([wikipedia.org](https://en.wikipedia.org/wiki/Resistor%E2%80%93transistor_logic)).
- *NOR and NAND gates using transistor*, TheoryCircuit ([theorycircuit.com](https://theorycircuit.com/digital-electronics/nor-and-nand-gates-using-transistor/)).
- *Logic Gates using Transistors*, Electronics Tutorials ([electronics-tutorials.ws](https://www.electronics-tutorials.ws/logic/logic-gates-using-transistors.html)).
- P. Horowitz and W. Hill, *The Art of Electronics*, 3rd ed., Cambridge University Press, 2015 (the BJT used as a switch).
- A. S. Sedra and K. C. Smith, *Microelectronic Circuits*, Oxford University Press (BJT switch and the logic NOT gate).
- T. L. Floyd, *Digital Fundamentals*, Pearson (logic-gate symbols and truth tables).

**Transistor part.** 2N3904 NPN, onsemi datasheet ([PDF](https://www.onsemi.com/pdf/datasheet/2n3904-d.pdf)), product page ([onsemi.com](https://www.onsemi.com/products/discrete-power-modules/general-purpose-and-low-vcesat-transistors/2n3904)).

**Highlighted source (additional).** The exact building block this design uses, scroll-to-text highlighted on the Wikipedia RTL page: [“a common-emitter stage with a base resistor”](https://en.wikipedia.org/wiki/Resistor%E2%80%93transistor_logic#:~:text=common-emitter%20stage%20with%20a%20base%20resistor).

---

## Regenerating the diagrams

```bash
pdflatex circuit.tex
pdflatex symbol.tex
pdftoppm -png -r 600 circuit.pdf images/circuit   # -> images/circuit-1.png
pdftoppm -png -r 600 symbol.pdf  images/symbol     # -> images/symbol-1.png
```

> Use `pdftoppm`, not `pdftocairo`, at high DPI the Cairo backend can garble the fonts.
