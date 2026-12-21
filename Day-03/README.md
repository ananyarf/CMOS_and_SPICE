# CMOS Circuit Design and Simulation: Day 3

> **Module:** Circuit Design and Simulation
> **Day:** 3
> **Focus:** CMOS inverter SPICE deck, VTC and switching threshold (Vm), sizing for a chosen Vm, robustness to W/L changes, rise and fall delay, and where equal delays matter (clock trees vs. datapaths).

Screenshots referenced below go in an `images/` folder next to this README.

---

## Table of contents

1. [The SPICE deck](#1-the-spice-deck)
2. [Static behaviour: switching threshold Vm](#2-static-behaviour-switching-threshold-vm)
3. [Deriving Vm for given sizes](#3-deriving-vm-for-given-sizes)
4. [Sizing for a desired Vm](#4-sizing-for-a-desired-vm)
5. [Robustness: changing the PMOS size](#5-robustness-changing-the-pmos-size)
6. [Delay measurements in ngspice](#6-delay-measurements-in-ngspice)
7. [Why equal rise and fall delay matters: clock trees and datapaths](#7-why-equal-rise-and-fall-delay-matters-clock-trees-and-datapaths)
8. [Day 3 takeaways](#8-day-3-takeaways)
9. [Equation quick reference](#9-equation-quick-reference)

---

## 1. The SPICE deck

A **SPICE deck** is a netlist that holds everything the simulator needs:

- **component connectivity** (which node each terminal connects to),
- **component values** (W and L of the PMOS and NMOS, load capacitance),
- **inputs** (sources and their voltages),
- **tap points** (the nodes whose waveforms we observe, here `in` and `out`),
- **simulation commands** and the **model file**.

### 1.1 Values used in the lecture

| Item | Value |
|---|---|
| NMOS W/L | 0.375 µm / 0.25 µm = 1.5 |
| PMOS W/L | 0.375 µm / 0.25 µm = 1.5 (assumed equal for now) |
| Load capacitance | 10 fF |
| VDD | 2.5 V |
| Input gate voltage | 2.5 V (DC value; the `.dc` command sweeps it) |

In practice the PMOS should be **wider** than the NMOS, because hole mobility is lower than electron mobility. Here we start with equal sizes and widen the PMOS later (section 5).

**Supply voltage and node:** supply voltages have historically scaled down with the technology node. A 0.25 µm process uses 2.5 V and a 0.18 µm process uses 1.8 V. (Older, larger nodes used higher supplies, for example 5 V around 1 µm, so "1 µm gives 1 V" is not the pattern.) The gate voltage and VDD here are both 2.5 V.

### 1.2 Naming the nodes and writing the deck

Identify the nodes first: `out` (drain of both transistors), `in` (both gates), `vdd`, and `0` (ground). Then write the elements:

```spice
.LIB "tsmc_025um_model.mod" CMOS_MODELS

M1 out in vdd vdd pmos W=0.375u L=0.25u
M2 out in 0   0   nmos W=0.375u L=0.25u
Cload out 0 10f
Vdd vdd 0 2.5
Vin in  0 2.5

* simulation commands
.op
.dc Vin 0 2.5 0.05
.end
```

Notes on the lecture version:

- The widths and lengths need a unit suffix (`u` for micrometre). The notes had `W=0.375` with no unit and a typo in `L=z0.25u`.
- MOSFET pin order is Drain, Gate, Source, Bulk. For the PMOS the source and bulk go to `vdd`, and for the NMOS to ground.
- `.dc Vin 0 2.5 0.05` sweeps the input from 0 to 2.5 V in 0.05 V steps, which gives the VTC.

---

## 2. Static behaviour: switching threshold Vm

The first evaluation category of an inverter is its **static behaviour**. The first quantity is the **switching threshold Vm**, the point on the VTC where `Vin = Vout`.

![VTC comparison for different W/L](images/diff_w_l.png)

Compare two inverters from the lecture:

| Inverter | Wn/Ln | Wp/Lp | Vm (read from graph) |
|---|---|---|---|
| Left graph | 1.5 | 1.5 | about 0.98 V |
| Right graph | 1.5 | 3.75 (2.5 times wider) | about 1.2 V |

With VDD = 2.5 V the ideal "middle" is 1.25 V. The equal-size inverter is shifted to the left (Vm too low, because the PMOS is weaker). With the PMOS made 2.5 times wider, Vm moves to almost exactly the middle.

The **shapes** of the two VTCs are the same. Changing the size only slides the transition left or right, and it stays sharp. This shows that a CMOS inverter is **robust**: its logic behaviour does not depend on exact transistor sizes.

### 2.1 What happens at Vm

At `Vin = Vout = Vm`:

```
VGSn = Vm,  VDSn = Vm   →  VDSn = VGSn  ≥  VGSn − VTn   (NMOS in saturation)
VGSp = Vm − VDD,  VDSp = Vm − VDD   →  PMOS also in saturation
```

Both devices are ON and in saturation at the same time, so a current flows directly from VDD to ground through the stack. This is the **short-circuit (direct-path) current**. It is not "leakage current" in the strict sense, which refers to the small subthreshold current of an OFF device. The short-circuit current is highest around Vm.

Current balance at Vm:

```
IDSp = − IDSn          →          IDSp + IDSn = 0
```

---

## 3. Deriving Vm for given sizes

Use the velocity-saturation-aware current equation from Day 2 (ignoring λ for now):

```
ID = k · [ VGT·VDSAT − VDSAT²/2 ]          with  VGT = VGS − VT,   k = k' · (W/L)
```

**Sign convention:** NMOS quantities are positive. PMOS quantities (`VTp`, `VDSATp`, `k'p`) are taken as negative, so `IDSp` comes out negative, consistent with `IDSp = −IDSn`.

At `Vin = Vout = Vm`:

```
IDSn = kn · [ (Vm − VTn)·VDSATn − VDSATn²/2 ]
IDSp = kp · [ (Vm − VDD − VTp)·VDSATp − VDSATp²/2 ]
```

Set `IDSn + IDSp = 0`. Factor out `VDSATn` and `VDSATp`:

```
kn·VDSATn · ( Vm − VTn − VDSATn/2 )  +  kp·VDSATp · ( Vm − VDD − VTp − VDSATp/2 ) = 0
```

Define the ratio of drive strengths:

```
r = ( kp · VDSATp ) / ( kn · VDSATn )          (positive, since kp and VDSATp are both negative)
```

Dividing the balance equation by `kn·VDSATn`:

```
( Vm − VTn − VDSATn/2 )  +  r · ( Vm − VDD − VTp − VDSATp/2 ) = 0
```

Collect the Vm terms:

```
Vm · (1 + r) = VTn + VDSATn/2  +  r · ( VDD + VTp + VDSATp/2 )
```

```
Vm = [ VTn + VDSATn/2 + r · ( VDD + VTp + VDSATp/2 ) ] / ( 1 + r )
```

When `VDD` is much larger than the thresholds and `VDSAT` values, the small terms drop out and the lecture's simple form results:

```
Vm ≈ r · VDD / ( 1 + r )          with   r = ( kp · VDSATp ) / ( kn · VDSATn )
```

This gives `Vm` directly for a particular pair of W/L values (they enter through `kn` and `kp`). Special case: `r = 1` gives `Vm = VDD/2`.

![Vm equations](images/equations.png)

---

## 4. Sizing for a desired Vm

Now reverse the question: we want `Vm` at a chosen value (for example the centre, VDD/2). What W/L ratio do we need?

Start from the same current balance, `IDSn = −IDSp`, and write `kn = k'n·(Wn/Ln)` and `kp = k'p·(Wp/Lp)`. Moving the minus sign into the PMOS expression (so that everything is positive):

```
k'n · (Wn/Ln) · VDSATn · ( Vm − VTn − VDSATn/2 )
      =
k'p · (Wp/Lp) · VDSATp · ( VDD − Vm + VTp + VDSATp/2 )
```

Here `k'p`, `VTp` and `VDSATp` are the signed (negative) PMOS values from section 3, and the two sides are both positive. Solving for the size ratio:

```
(Wp/Lp)     k'n · VDSATn · ( Vm − VTn − VDSATn/2 )
-----------  =  ---------------------------------------------------------
(Wn/Ln)       k'p · VDSATp · ( VDD − Vm + VTp + VDSATp/2 )
```

where `k'n = μn·Cox` and `k'p = μp·Cox` are the process gain factors.

**Interpretation for `Vm = VDD/2`** (with VDD much larger than VT and VDSAT, so `r = 1`):

```
(Wp/Lp) / (Wn/Ln)  ≈  ( k'n · VDSATn ) / ( k'p · VDSATp )
```

For long-channel devices (`VDSAT ≈ VGT`, same for both) this reduces roughly to `μn / μp`, which is about 2 to 3. That is why a PMOS about 2 to 2.5 times wider than the NMOS centres the VTC.

---

## 5. Robustness: changing the PMOS size

To test robustness, keep the NMOS fixed and make the PMOS `x` times larger, `Wp/Lp = x · Wn/Ln`, then measure the rise delay, fall delay and Vm.

**Lecture table (screenshot from the video):**

| Wp/Lp | Rise delay | Fall delay | Vm |
|---|---:|---:|---:|
| 1 × Wn/Ln | 148 ps | 71 ps | 0.99 V |
| 2 × Wn/Ln | 80 ps | 76 ps | 1.20 V |
| 3 × Wn/Ln | 57 ps | 80 ps | 1.25 V |
| 4 × Wn/Ln | 45 ps | 84 ps | 1.35 V |
| 5 × Wn/Ln | 37 ps | 88 ps | 1.40 V |

![Delay and Vm table](images/table.png)

**My own SKY130 run:** the SKY130 PFET model has no bin for `W = 0.36 µm, L = 0.15 µm`, so the equal-size case (Wp/Lp = Wn/Ln) cannot be simulated with those dimensions. I used the lecture screenshot for that case. For SKY130 I ran only one sizing: `Wp = 0.84 µm`, `Wn = 0.36 µm`, `L = 0.15 µm` (ratio 2.33, VDD = 1.8 V). Its results are in section 6.

### 5.1 Observation 1: Vm hardly moves once the PMOS is wider

From the table:

| Step | Change in Vm |
|---|---|
| 1× to 2× | +0.21 V |
| 2× to 3× | +0.05 V |
| 3× to 4× | +0.10 V |
| 4× to 5× | +0.05 V |

Between 2× and 5×, Vm moves by only 0.2 V in total, while the PMOS area grows 2.5 times. This is an advantage: a **manufacturing error in transistor width shifts Vm only a little**.

The reason is in the Vm formula `Vm ≈ r·VDD/(1+r)`. Taking the derivative with respect to `r`:

```
dVm/dr = VDD / (1 + r)²        so        ΔVm/Vm = (Δr/r) / (1 + r)
```

The larger `r` is, the smaller the effect of a given relative error in `r`:

| r | A 10 % error in r changes Vm by about |
|---|---|
| 1 | 5 % |
| 2.5 | 2.9 % |
| 5 | 1.7 % |

(Note that the table gives the biggest jump between 1× and 2×, so the "flat" region starts at about 2×, not at 1×.)

### 5.2 Observation 2: equal rise and fall delay near 2×

- With equal sizes (1×), the PMOS is much weaker than the NMOS, so the rise delay (148 ps) is about twice the fall delay (71 ps).
- At **2×** the two delays are almost equal (80 ps vs 76 ps).
- Beyond that, a wider PMOS makes the rise faster, but the fall delay creeps up (76 to 88 ps) because the bigger PMOS adds more drain capacitance at the output.

The exact "equal delay" ratio depends on the technology. Here it is about 2×, and for other processes it will differ.

The reason for the 2× to 2.5× is that the on-resistance of the PMOS is about 2 to 2.5 times that of an NMOS of the same W/L (lower hole mobility). Resistance is inversely proportional to width, so making the PMOS 2 to 2.5 times wider brings the two resistances in line. The `R × Cload` charge and discharge times then match.

---

## 6. Delay measurements in ngspice

### 6.1 Switching threshold from the DC sweep

```text
meas dc VM WHEN v(out)=v(in) CROSS=1
```

This finds where the output voltage equals the input voltage during the `.dc` sweep. (Write `v(out)=v(in)` with the `v()`, as above.) Result for the SKY130 inverter with `Wp = 0.84 µm`, `Wn = 0.36 µm`:

```
VM = 0.87691 V          (ideal centre = VDD/2 = 0.9 V)
```

The values differ from the lecture example because they come from a different technology (SKY130, VDD = 1.8 V, L = 0.15 µm) than the 0.25 µm lecture example. Vm is slightly below the centre, which means the NMOS is a little stronger than the PMOS at this sizing. A ratio a little above 2.33 would move it to 0.9 V.

![VTC measurement](images/vtc_measure.png)

### 6.2 Propagation delays from the transient analysis

Measure at the 50 % points. For VDD = 1.8 V, that is 0.9 V.

```text
meas tran tPHL TRIG v(in) VAL=0.9 RISE=1 TARG v(out) VAL=0.9 FALL=1
meas tran tPLH TRIG v(in) VAL=0.9 FALL=1 TARG v(out) VAL=0.9 RISE=1
let tPD = (tPHL + tPLH) / 2
print tPHL tPLH tPD
```

| Quantity | Meaning | Result |
|---|---|---|
| `tPHL` | Input rising 50 % to output falling 50 % | 288.2 ps (trig 50 ps, targ 338.2 ps) |
| `tPLH` | Input falling 50 % to output rising 50 % | 332.6 ps (trig 2.150 ns, targ 2.483 ns) |
| `tPD` | Average propagation delay, `(tPHL + tPLH)/2` | 310.4 ps |

`tPLH` is larger than `tPHL`: the PMOS is still a little weaker than the NMOS even at 2.33×. This agrees with the Vm result above (Vm slightly below VDD/2).

![Transient measurement](images/trans_measure.png)

---

## 7. Why equal rise and fall delay matters: clock trees and datapaths

### 7.1 Clock trees (H-tree)

A clock network distributes a clock to thousands of flip-flops. An **H-tree** is a symmetric tree structure that gives every sink the same wire length, so that the clock arrives at all sinks at about the same time (low skew).

If the buffers in the tree have unequal rise and fall delays:

- the high and low phases of the clock are stretched by different amounts at each stage,
- this **duty-cycle distortion** accumulates through every level of the tree,
- the minimum pulse width can be violated, and rising and falling edges arrive at different times at different sinks.

So clock inverters and buffers are sized with a wider PMOS (about 2 to 2.5 times) to make tPLH about equal to tPHL, which keeps the duty cycle at 50 %. This costs area: a balanced inverter has a PMOS about 2.5 times the NMOS, so its area is about `(1 + 2.5)/(1 + 1) = 1.75` times that of an equal-size inverter. For a clock tree that cost is worth paying.

### 7.2 Datapaths

In a datapath (adders, multiplier trees, ALU logic) a signal passes through many gates and the total delay is the sum of the stages. Each stage sees alternating rising and falling edges, so what matters is the total of the rise and fall delays along the path, plus area and power.

Illustration using the table in section 5 (a chain of 4 inverters, alternating, so 2 rising and 2 falling transitions; this treats each stage as having the table's load, which ignores the extra input capacitance a wider PMOS puts on the previous stage):

| PMOS size | 2 × rise + 2 × fall | Relative PMOS area |
|---|---:|---:|
| 1× | 2·148 + 2·71 = 438 ps | 1× |
| 2× | 2·80 + 2·76 = 312 ps | 2× |
| 3× | 2·57 + 2·80 = 274 ps | 3× |
| 5× | 2·37 + 2·88 = 250 ps | 5× |

Going from 1× to 2× saves 126 ps. Going from 3× to 5× saves only 24 ps (about 9 %) while the PMOS area grows by two thirds. Because a wider PMOS also loads the stage driving it, the real benefit is smaller still. So in a datapath, designers usually choose a moderate PMOS size (or favour only the more critical edge), not the largest.

The rule: use a balanced inverter where symmetric edges matter (clock paths, where duty cycle and skew matter), and use smaller PMOS sizing where area, power and input capacitance matter more than perfect symmetry (general datapath logic).

---

## 8. Day 3 takeaways

1. A SPICE deck contains connectivity, component values, inputs, tap points, simulation commands and the model file.
2. The switching threshold `Vm` is where `Vin = Vout`. Both transistors are ON and in saturation there, so short-circuit current flows.
3. Setting `IDSn + IDSp = 0` gives `Vm ≈ r·VDD/(1+r)` with `r = kp·VDSATp / (kn·VDSATn)`.
4. Using the same balance, the required size ratio `(Wp/Lp)/(Wn/Ln)` for a chosen Vm can be computed (about `μn/μp` for Vm at the centre).
5. Changing the PMOS size shifts the VTC but does not change its shape, so CMOS is robust.
6. For larger ratios Vm changes only slightly, so width errors in fabrication are tolerated.
7. A PMOS about 2 to 2.5 times wider than the NMOS gives roughly equal rise and fall delays, because its on-resistance is about that much higher at equal W/L.
8. Equal delays matter in clock trees (duty cycle and skew). Smaller PMOS sizing can be preferred in datapaths where area and loading matter.
9. SKY130 check: Wp = 0.84 µm, Wn = 0.36 µm gives Vm = 0.877 V, tPHL = 288 ps, tPLH = 333 ps, tPD = 310 ps.

Next topic: **noise margins**, the second evaluation category.

---

## 9. Equation quick reference

```
Current in one device            ID = k · [ VGT·VDSAT − VDSAT²/2 ],   k = k'·(W/L),   VGT = VGS − VT

At Vm                            Vin = Vout = Vm,   IDSn + IDSp = 0
Drive-strength ratio             r  = ( kp · VDSATp ) / ( kn · VDSATn )

Switching threshold (full)       Vm = [ VTn + VDSATn/2 + r·( VDD + VTp + VDSATp/2 ) ] / ( 1 + r )
Switching threshold (VDD big)    Vm ≈ r · VDD / ( 1 + r )
Centre of the VTC                r = 1  →  Vm = VDD / 2

Size ratio for a chosen Vm       (Wp/Lp)     k'n·VDSATn·( Vm − VTn − VDSATn/2 )
                                 -------  =  ---------------------------------------------
                                 (Wn/Ln)     k'p·VDSATp·( VDD − Vm + VTp + VDSATp/2 )

Sensitivity of Vm to r           ΔVm/Vm = (Δr/r) / (1 + r)

Propagation delay                tPD = ( tPHL + tPLH ) / 2
```

> **Note:** these are simplified first-order models used to explain the ideas. Real SKY130 and TSMC models are more detailed, so simulated numbers will differ from the hand formulas.
