# NOR Gate

A NOR gate outputs `1` **only when both inputs are `0`**. It is the inverse of OR
(`Y = A + B` with the result inverted), and is one of the two *universal* gates — any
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

`0` is **not** an empty wire — it is the output **actively connected to ground (0 V)**
through a conducting transistor. `1` is the output connected to **+5 V**. A wire connected
to *nothing* is a separate, undefined **floating** state, which we always avoid.

---

## How it is built

Two NPN transistors in **parallel**: their collectors are tied together and share a single
pull-up resistor `R_C` to `+5 V`; both emitters go to ground; each input drives one base
through its own base resistor. The output is the common collector.

<img src="images/circuit.png" width="820">

How it works — **either** transistor that turns on drags the output down:

- **A or B is `1`:** that transistor turns ON and **pulls the output to ground** → `0`.
- **Both `0`:** both transistors OFF, so `R_C` **pulls the output up to +5 V** → `1`.

This "parallel transistors" structure is the natural gate of resistor-transistor logic, which
is why NOR is so fundamental: `Y = NOT(A OR B)`.

---

## Components

### Transistors — 2N3904  (×2: Q1, Q2)

- **Type:** **NPN** *bipolar junction transistor* (BJT) — a current-controlled switch: a
  small current into the **base** lets a much larger current flow from **collector** to
  **emitter**. Here each transistor is used fully on/off, as a switch.
- **Package:** TO-92 (small black half-cylinder of plastic with 3 legs).
- **Pinout:** hold it with the **flat face toward you and the legs pointing down** — the pins
  are **E – B – C** (Emitter, Base, Collector) from left to right.
- **Key ratings:** V_CE ≈ **40 V** max, I_C ≈ **200 mA** max, current gain *hFE* ≈ **100–300**.
- **Why NPN (not PNP)?** The emitters sit at **ground**, so a HIGH (+5 V) on either base
  turns that transistor ON and drags the shared output **down to ground**. A PNP works
  upside-down (emitter at +5 V, on when the base is LOW) and would need the circuit re-wired.
- **Substitutes:** 2N2222, PN2222, BC547 — any general-purpose NPN. **Re-check the pinout.**

### Resistors

| Ref | Value | Job |
|:---:|:-----:|:----|
| R_B1, R_B2 | **10 kΩ** | **Base resistors** — one per input; limit base current while switching the transistor fully on. |
| R_C | **1 kΩ**  | **Shared collector pull-up** — provides the HIGH (+5 V) level; either transistor can pull the output low through it. |

### Power

- A **+5 V** supply rail and a common **GND** (0 V) reference.

---

## Regenerating the diagrams

```bash
pdflatex circuit.tex
pdflatex symbol.tex
pdftoppm -png -r 600 circuit.pdf images/circuit   # -> images/circuit-1.png
pdftoppm -png -r 600 symbol.pdf  images/symbol     # -> images/symbol-1.png
```

> Use `pdftoppm`, not `pdftocairo` — at high DPI the Cairo backend can garble the fonts.
