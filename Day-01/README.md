# CMOS Circuit Design and Simulation: Day 1

> **Module:** Circuit Design and Simulation
> **Day:** 1
> **Focus:** CMOS inverter, NMOS structure, threshold voltage and body effect, drain current, operating regions, SPICE models, and the first NMOS simulation with the SKY130 PDK.

Screenshots referenced in this README go in an `images/` folder next to it.

---

## Table of contents

1. [Why circuit design and SPICE?](#1-why-circuit-design-and-spice)
2. [NMOS: four-terminal device and physical structure](#2-nmos-four-terminal-device-and-physical-structure)
3. [Threshold voltage and channel formation](#3-threshold-voltage-and-channel-formation)
4. [Drain current: resistive (linear) operation](#4-drain-current-resistive-linear-operation)
5. [Saturation region and pinch-off](#5-saturation-region-and-pinch-off)
6. [Introduction to SPICE](#6-introduction-to-spice)
7. [Lab: working with the SKY130 model files](#7-lab-working-with-the-sky130-model-files)
8. [Day 1 takeaways](#8-day-1-takeaways)
9. [Equation quick reference](#9-equation-quick-reference)

---

## 1. Why circuit design and SPICE?

A logic gate is a set of transistors connected in a particular way so that it performs the required function. The simplest example is the **CMOS inverter**, which uses one PMOS and one NMOS. Different combinations of PMOS and NMOS transistors give NAND, NOR and the other gates.

In this module we will:

- study the CMOS inverter,
- look at the characteristic curves of NMOS and PMOS transistors,
- simulate the inverter waveform,
- use the waveform to measure **cell delay** and **transition time**,
- see how transistor parameters, especially **W/L**, change the drive current and the waveform.

### 1.1 Why is SPICE required?

Static timing analysis (STA) uses cell delays and output transitions. These numbers come from characterizing standard cells with transistor-level circuit simulation. SPICE gives realistic voltage and current waveforms, and effects such as input slew, output loading and crosstalk show up in the measured delays.

Without transistor-level simulation there would be no delay numbers at all. A purely logical (0/1) model has no delay and no crosstalk.

### 1.2 Example: buffer delay and lookup tables

Consider buffer 1 driving two buffers at the next level.

| Net | Load |
|---|---|
| Output of buffer 1 | 60 fF |
| Output of level-2 buffer B | 50 fF |
| Output of level-2 buffer C | 50 fF |

A standard-cell timing table is indexed by **input slew** and **output load capacitance**. The delay for the cell is read at the intersection of the two.

Suppose buffer 1 has an input slew of 40 ps and an output load of 60 fF.

- If the table has an entry for exactly (40 ps, 60 fF), use it.
- If the table has no 60 fF column but has 50 fF and 70 fF, STA **interpolates** between the two neighbouring entries. If the slew is also between two table rows, it interpolates in both directions (bilinear interpolation).
- **Extrapolation** is used only when the required point lies outside the table range, and it is less accurate.

![Buffer example](images/1_buffer_example.png)

### 1.3 Where do the table values come from?

Every entry is produced by **characterizing** the cell: running a SPICE simulation of the transistor-level circuit at that slew and load. Different cells have different transistor structures and sizes, so their tables differ.

We learnt delay models, but are the models accurate? To check a table value:

1. Take the same input slew and the same output load as the table entry.
2. Apply them to the transistor-level circuit in SPICE.
3. Measure the delay from the simulated waveform.
4. Compare it with the value in the timing table.

So the source of the numbers that STA relies on is SPICE, and SPICE accuracy depends on how well the NMOS and PMOS are modelled. That is why we first study the transistor in detail.

---

## 2. NMOS: four-terminal device and physical structure

An NMOS has four terminals:

1. **Gate (G)**
2. **Drain (D)**
3. **Source (S)**
4. **Body / Bulk (B)**

A simplified NMOS consists of:

- a **p-type substrate**,
- **isolation regions** that separate neighbouring transistors,
- two heavily doped **n+ diffusion regions** that form the source and drain,
- a thin **gate oxide** (SiO₂) over the region between source and drain,
- a **gate electrode**: poly-silicon, or metal in modern processes.

A PMOS is complementary: it is built in an n-type well/body with p+ source and drain regions.

The body of an NMOS is normally tied to the lowest potential (ground), and the body of a PMOS to the highest (VDD). A different body voltage changes the source-to-body bias and therefore the threshold voltage. This is the **body effect** (section 3.3).

![NMOS cross-section](images/2_nmos.png)

---

## 3. Threshold voltage and channel formation

The **threshold voltage VT** is the gate-to-source voltage at which a strong inversion layer forms at the semiconductor surface, creating a conducting channel from source to drain.

### 3.1 NMOS with VGS = 0

Assume source, drain and body are all at 0 V:

```
VGS = 0,   VDS = 0,   VBS = 0
```

The source-body and drain-body junctions are PN junctions with 0 V across them, so both are off. There is no inversion channel, so the source-to-drain resistance is very high and there is no connection between source and drain.

### 3.2 Increasing the gate voltage

1. With a small positive VGS, the gate repels **holes** (the majority carriers of the p-substrate) away from the surface under the gate.
2. This leaves fixed negative acceptor ions, which form a **depletion region**. There are still no mobile electrons, so the device is **off (cutoff)**.
3. As VGS rises, the depletion region widens and the surface potential increases.
4. At a high enough VGS, **electrons** (the minority carriers) collect at the surface.
5. When the surface electron concentration is high enough, the surface behaves like n-type material. This is **strong inversion**, and it forms an n-channel connecting source and drain.

The gate voltage at which strong inversion occurs is **VT**.

Once the depletion region has reached its maximum width it stops growing. Any further increase in VGS brings in more electrons from the heavily doped n+ source, which acts as a reservoir. The channel conductivity is then controlled by VGS.

For VGS < VT the NMOS is in the **cutoff** region.

### 3.3 Body effect: two source-to-body bias cases

| Case | Condition | Inversion starts at |
|---|---|---|
| 1 | `VSB = 0` | `VGS = VT0` |
| 2 | `VSB > 0` | `VGS = VT0 + ΔV` |

For an NMOS, a positive VSB reverse-biases the source-body PN junction. That widens the depletion region, so more depletion charge has to be supported by the gate before inversion starts. The gate therefore needs extra voltage, and the inversion layer forms at a higher VGS.

(Think of it as the channel charge being pulled towards the source. The key physical reason is the larger depletion charge.)

```
VT (VSB > 0)  >  VT (VSB = 0)
```

**Conclusion:** in the presence of substrate bias VSB, additional potential is required for strong inversion.

![Body effect: two cases](images/3_2_scenario.png)

### 3.4 Body-effect equation

```
VT = VT0 + γ · ( √(2φF + VSB) − √(2φF) )
```

with

```
γ   = √(2 · q · εsi · NA) / Cox        (body-effect coefficient)
Cox = εox / tox                        (oxide capacitance per unit area)
εox = εr · ε0                          (εr ≈ 3.9 for SiO₂)
φF  = φt · ln(NA / ni)                 (Fermi potential, magnitude, p-substrate)
φt  = k · T / q                        (thermal voltage, about 26 mV at room temperature)
```

| Symbol | Meaning |
|---|---|
| `VT` | Threshold voltage at the applied body bias |
| `VT0` | Threshold voltage when VSB = 0 |
| `γ` | Body-effect coefficient |
| `φF` | Fermi potential of the substrate (magnitude) |
| `VSB` | Source-to-body voltage, `VS − VB` |
| `q` | Electron charge |
| `εsi` | Permittivity of silicon |
| `NA` | Acceptor doping of the p-substrate |
| `ni` | Intrinsic carrier concentration of silicon |
| `tox` | Gate-oxide thickness |
| `εox` | Gate-oxide permittivity |
| `k`, `T` | Boltzmann constant, absolute temperature |

**Technology note:** these values come from the foundry in the model files. We do not derive them, we supply them to SPICE. Real models use a more detailed threshold equation than this simplified one.

---

## 4. Drain current: resistive (linear) operation

Once the channel exists, how does the drain current depend on VGS and VDS?

### 4.1 Channel charge with VDS = 0

The inversion charge per unit area is proportional to the gate overdrive:

```
VOV = VGS − VT
Qi  ≈ −Cox · (VGS − VT)
```

It is negative because electrons are the carriers. This holds only when the channel potential is 0 V everywhere, that is, when there is no VDS.

### 4.2 Channel charge with VDS > 0

Let `x` be the position along the channel from the source (`0 ≤ x ≤ L`), and `V(x)` the channel potential at `x` relative to the source. Then `V(0) = 0` at the source and `V(L) = VDS` at the drain.

Without VDS, every point sees a gate-to-channel voltage of VGS. With VDS, the gate-to-channel voltage at position `x` is `VGS − V(x)`, which is different at every point. So:

```
Qi(x) = −Cox · [ VGS − V(x) − VT ]
```

Example: VGS = 1 V, VDS = 0.05 V, VT = 0.45 V. VGS > VT, so the NMOS is on, and there is a 0.05 V potential difference between drain and source.

### 4.3 Drift current

There are two kinds of current in a device:

1. **Drift current:** caused by an electric field (potential difference).
2. **Diffusion current:** caused by a carrier-concentration difference.

For the long-channel derivation we use the **drift current**: carrier velocity multiplied by the available charge and the channel width.

```
ID = −vn(x) · Qi(x) · W
vn(x) = μn · dV/dx        (electron velocity, μn = electron mobility)
```

Substituting `Qi(x)`:

```
ID · dx = μn · Cox · W · [ VGS − VT − V ] · dV
```

Integrate over the channel, `x` from 0 to L and `V` from 0 to VDS:

```
ID · L = μn · Cox · W · [ (VGS − VT) · VDS − VDS² / 2 ]
```

So the long-channel linear-region equation is:

```
ID = μn · Cox · (W/L) · [ (VGS − VT) · VDS − VDS² / 2 ]        valid for VDS ≤ VGS − VT
```

This is the model SPICE-style simulators build on. We supply the technology constants and it computes the drain current.

Define the **gain factor**:

```
kn = μn · Cox · (W/L)
```

Then:

```
ID = kn · [ (VGS − VT) · VDS − VDS² / 2 ]
```

**Small-VDS approximation.** For very small VDS, the `VDS²/2` term is negligible:

```
ID ≈ kn · (VGS − VT) · VDS
```

Here ID is linear in VDS, so the transistor acts like a voltage-controlled resistor. That is why this is the **resistive** (linear) region. This is only an approximation. The exact long-channel equation keeps the `VDS²/2` term.

### 4.4 Sweeping VGS and VDS

To see how VGS and VDS affect ID, we sweep both:

- VGS from 0 to 2.5 V in steps of 0.5 V,
- VDS from 0 up to the relevant operating range (for example 0 to VGS − VT in the linear region),
- example threshold voltage: VT = 0.45 V.

SPICE runs these sweeps and plots ID against VDS for each VGS (see the lab).

---

## 5. Saturation region and pinch-off

At the drain end of the channel, the gate-to-channel voltage is `VGS − VDS`. As VDS rises with VGS fixed, this voltage falls. Inversion is still present at the drain end as long as:

```
VGS − VDS > VT
```

At the **pinch-off boundary**:

```
VGS − VDS = VT        or equivalently        VDS = VGS − VT = VOV
```

When

```
VDS ≥ VGS − VT
```

the surface inversion at the drain end vanishes (it is **pinched off**) and the device is in **saturation**.

Current still flows: carriers travel along the channel and are swept across the pinched-off region by the high field near the drain. But the channel voltage stays fixed at `VGS − VT`, so the current no longer depends on VDS (to first order).

### 5.1 Example table (VGS = 1 V, VT = 0.45 V)

Here pinch-off starts at `VDS = VGS − VT = 0.55 V`.

| VDS (V) | VGS − VDS (V) | Compared with VT = 0.45 V | Region |
|---:|---:|:---:|---|
| 0.05 | 0.95 | `>` | Linear |
| 0.25 | 0.75 | `>` | Linear |
| 0.45 | 0.55 | `>` | Linear |
| 0.55 | 0.45 | `=` | Boundary (pinch-off) |
| 0.75 | 0.25 | `<` | Saturation |
| 0.95 | 0.05 | `<` | Saturation |

With VGS = 2 V instead, `VGS − VT = 1.55 V`, so VDS has to reach 1.55 V before the device saturates. A table for VDS = 0.05 to 0.95 V would then show only linear operation.

![Saturation region](images/4_saturation_region.png)

### 5.2 Ideal saturation current

At the boundary, substitute `VDS = VGS − VT` into the linear equation:

```
ID = kn · [ (VGS − VT)² − (VGS − VT)² / 2 ]
```

```
ID,sat = (kn / 2) · (VGS − VT)²
       = (1/2) · μn · Cox · (W/L) · (VGS − VT)²
```

In the ideal model the saturation current is independent of VDS, so the transistor looks like a perfect current source. In reality it is not constant.

### 5.3 Channel-length modulation

As VDS increases beyond pinch-off, the depletion region at the drain grows and the **effective channel length shrinks**. This is **channel-length modulation**. A first-order correction multiplies the current by `(1 + λ·VDS)`:

```
ID = (kn / 2) · (VGS − VT)² · (1 + λ · VDS)
```

λ is the **channel-length modulation parameter**. A larger VDS gives a slightly higher saturation current in this model.

### 5.4 Summary of NMOS operating regions

| Region | Condition | Drain current |
|---|---|---|
| Cutoff | `VGS < VT` | about 0 |
| Linear (resistive) | `VGS > VT` and `VDS ≤ VGS − VT` | `kn · [ (VGS − VT)·VDS − VDS²/2 ]` |
| Saturation | `VGS > VT` and `VDS ≥ VGS − VT` | `(kn/2) · (VGS − VT)² · (1 + λ·VDS)` |

---

## 6. Introduction to SPICE

SPICE is a circuit-simulation engine with **predefined device models**: the equations we derived above, in a more accurate form. We give it:

1. a **model file** with the transistor model information and process parameters,
2. a **netlist** describing the circuit connections and component values,
3. **simulation commands** saying which analysis to run.

SPICE calculates the voltages and currents. The resulting waveforms give the delays, and these are later used for STA.

### 6.1 Models and model parameters

> **Model vs. model parameter:** VT and ID are computed by the *models* (equations). VT0, γ, λ and similar constants are the *model parameters* those equations use.

Examples of model parameters:

- threshold-voltage parameters (`VTH0`, `VT0`),
- oxide thickness `TOX`,
- carrier mobility `U0`,
- body-effect parameters (`GAMMA1`),
- channel-length modulation parameter λ.

Every technology node has its own values. We give them to SPICE through the **model file** (the "SPICE model parameters"). A real model file has many more parameters than the simplified equations in these notes.

### 6.2 Example circuit and netlist

The test circuit has:

- an NMOS **M1**,
- a drain supply **Vdd**,
- an input source **Vin**,
- a resistor **R1** between the input source and the gate.

![SPICE netlist circuit](images/5_spice_netlist.png)

Values used in the lecture:

| Item | Value |
|---|---|
| Vin | 2.5 V |
| R1 | 55 Ω |
| M1 width W | 1.8 µm |
| M1 length L | 1.2 µm |
| VDD | 2.5 V |
| VSS | 0 V |

About **R1**: the gate is insulated by the oxide, so no DC current flows into it and there is no DC voltage drop across R1. It acts as a series resistance in the input path. It matters during transients, because the gate has capacitance and a current flows while the gate voltage changes.

First name the nodes (`vdd`, `n1` for the gate, `in`, and `0` for ground), then write each element in SPICE syntax:

```spice
* NMOS example circuit
M1 vdd n1 0 0 nmos W=1.8u L=1.2u
R1 in n1 55
Vdd vdd 0 2.5
Vin in 0 2.5
```

The MOSFET pin order is fixed:

```spice
Mname Drain Gate Source Bulk ModelName
```

So in `M1 vdd n1 0 0 nmos`: drain = `vdd`, gate = `n1`, source = `0`, bulk = `0`. Then come the model name and the width and length.

Writing netlists by hand gets difficult for bigger circuits. The exact instance syntax and parameter names depend on the simulator and the model library.

### 6.3 Including the technology model

The netlist must say where the `nmos` model comes from and what its constants are. A schematic model library looks like this:

```spice
.lib CMOS_MODELS

.MODEL nmos NMOS (
+ TOX=...
+ VTH0=...
+ U0=...
+ GAMMA1=...
)

.MODEL pmos PMOS (
+ TOX=...
+ VTH0=...
+ U0=...
+ GAMMA1=...
)

.endl CMOS_MODELS
```

This is only illustrative. The real file is a huge list of parameters, and names and syntax must match the foundry library. Save it with a name such as:

```text
xxxx_025um_model.mod
```

and include the section you need in the top-level netlist:

```spice
.LIB "xxxx_025um_model.mod" CMOS_MODELS
```

`CMOS_MODELS` is the section of the file to pick up. In a SPICE netlist, a line starting with `*` is a comment. After this we add the **simulation commands**, which define the voltage levels and sweeps.

---

## 7. Lab: working with the SKY130 model files

### 7.1 Files inspected

The files are in the `sky130CircuitDesignWorkshop` repository.

```bash
cd ~/sky130CircuitDesignWorkshop/design/sky130_fd_pr/cells/nfet_01v8/
less sky130_fd_pr__nfet_01v8__tt.pm3.spice
```

![Model parameter view](images/6_model_parameter_view.png)

```bash
cd ~/sky130CircuitDesignWorkshop/design/sky130_fd_pr/cells/nfet_01v8/
less sky130_fd_pr__nfet_01v8__tt.corner.spice
```

What to notice:

- The model parameters are given for **specific W and L ranges**. A transistor whose dimensions fall outside every supported range will not simulate.
- `tt` means the **typical-typical** process corner.
- The main library file, `sky130_fd_pr/models/sky130.lib.spice`, includes the NFET and PFET models for the chosen corner. It is common to both device types.

### 7.2 SPICE netlist: `day1_nfet_idvds_L2_W5.spice`

```spice
* Model Description
.param temp=27

* Including SKY130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2

R1 n1 in 55

Vdd vdd 0 1.8V
Vin in 0 1.8V

* Simulation commands
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc

.end
```

### 7.3 Line-by-line explanation

| Line | Meaning |
|---|---|
| `.param temp=27` | Sets a parameter `temp` to 27. How temperature is applied is decided by the simulator and model library. |
| `.lib "...sky130.lib.spice" tt` | Includes the SKY130 library, **tt** corner. |
| `XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2` | NMOS from the library. The `X` prefix means a **subcircuit** instance. Pin order is D, G, S, B. W = 5 and L = 2 (micrometres in this workshop; confirm in the subcircuit definition). |
| `R1 n1 in 55` | 55 Ω resistor between the gate node `n1` and the input node `in`. |
| `Vdd vdd 0 1.8V` | Drain supply. |
| `Vin in 0 1.8V` | Input (gate-drive) source. |
| `.op` | DC operating-point analysis. |
| `.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2` | Nested DC sweep. `Vdd` is the **inner** sweep (0 to 1.8 V in 0.1 V steps). `Vin` is the **outer** sweep (0 to 1.8 V in 0.2 V steps). The result is one ID-VDS curve for each VGS value. |

Because no DC current flows into the gate, `VGS = Vin`, and `VDS = Vdd`. The drain current is the current through the `Vdd` source (ngspice reports it with a negative sign).

L = 2 µm is a long channel for this process, so the first-order equations from this module describe the curves reasonably well.

### 7.4 Simulation commands

| Command | Purpose |
|---|---|
| `.op` | Calculates the DC operating point. |
| `.dc` | Sweeps one or more independent sources. |
| `.control` | Starts the ngspice control section. |
| `run` | Runs the analysis. |
| `display` | Lists the available vectors and plots. |
| `setplot dc1` | Selects the `dc1` plot (the DC sweep results). |
| `.endc` | Ends the control section. |
| `.end` | Ends the netlist. |

### 7.5 Run and plot

```bash
ngspice day1_nfet_idvds_L2_W5.spice
```

At the ngspice prompt, plot the drain current (the current through `Vdd`, sign flipped) against `Vdd`:

```text
plot -vdd#branch
```

![Day 1 waveform](images/7_day1_waveform.png)

You should see a family of curves, one for each VGS (`Vin`) value: the current rises roughly linearly at small VDS (resistive region), then flattens in saturation with a slight upward slope from channel-length modulation. A higher VGS gives a higher curve.

---

## 8. Day 1 takeaways

1. CMOS gates are built by connecting PMOS and NMOS transistors in suitable configurations.
2. SPICE simulates transistor-level behaviour. Its waveforms are the source of the delay values in STA tables.
3. Delay tables are indexed by input slew and output load. STA interpolates between entries and extrapolates only outside the table.
4. An NMOS has four terminals: gate, drain, source and body.
5. A positive VGS first depletes the surface, and at VT creates an inversion channel.
6. A positive VSB raises VT (body effect).
7. The long-channel drain current has a linear-region equation and a saturation-region equation.
8. Pinch-off occurs at VDS = VGS − VT.
9. Channel-length modulation explains why real saturation current rises slightly with VDS.
10. SPICE needs a netlist and technology model files. SKY130 provides process-specific models.

---

## 9. Equation quick reference

```
Oxide capacitance          Cox = εox / tox
Thermal voltage            φt  = k·T / q
Fermi potential            φF  = φt · ln(NA / ni)
Body-effect coefficient    γ   = √(2·q·εsi·NA) / Cox
Threshold voltage          VT  = VT0 + γ · ( √(2φF + VSB) − √(2φF) )

Inversion charge           Qi(x) = −Cox · [ VGS − VT − V(x) ]

Gain factor                kn  = μn · Cox · (W/L)
Linear region              ID  = kn · [ (VGS − VT)·VDS − VDS²/2 ]
Small-VDS approximation    ID ≈ kn · (VGS − VT) · VDS

Saturation boundary        VDS,sat = VGS − VT
Ideal saturation           ID  = (kn/2) · (VGS − VT)²
With channel-length mod.   ID  = (kn/2) · (VGS − VT)² · (1 + λ·VDS)
```

> **Accuracy note:** these are the standard simplified long-channel equations used to explain the concepts. Real SKY130 simulations use foundry compact models, which include many more effects.
