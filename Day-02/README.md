# CMOS Circuit Design and Simulation: Day 2

> **Module:** Circuit Design and Simulation
> **Day:** 2
> **Focus:** NMOS output characteristics, long-channel vs. short-channel behaviour, velocity saturation, a unified drain-current model, threshold-voltage extraction, and the CMOS inverter voltage-transfer characteristic (VTC).

Screenshots referenced in this README go in an `images/` folder next to it.

---

## Table of contents

1. [Reviewing the NMOS output characteristics](#1-reviewing-the-nmos-output-characteristics)
2. [Comparing a larger-node and a lower-node MOSFET](#2-comparing-a-larger-node-and-a-lower-node-mosfet)
3. [ID-VGS characteristics at constant VDS](#3-id-vgs-characteristics-at-constant-vds)
4. [Velocity saturation](#4-velocity-saturation)
5. [Drain-current model including velocity saturation](#5-drain-current-model-including-velocity-saturation)
6. [A unified drain-current model](#6-a-unified-drain-current-model)
7. [Why can the lower-node device have a smaller current?](#7-why-can-the-lower-node-device-have-a-smaller-current)
8. [CMOS inverter: MOSFET as a switch](#8-cmos-inverter-mosfet-as-a-switch)
9. [Relating NMOS and PMOS characteristics](#9-relating-nmos-and-pmos-characteristics)
10. [Building the VTC from the transistor characteristics](#10-building-the-vtc-from-the-transistor-characteristics)
11. [Day 2 takeaways](#11-day-2-takeaways)
12. [Equation quick reference](#12-equation-quick-reference)

---

## 1. Reviewing the NMOS output characteristics

The first waveform shows the NMOS drain current `ID` as the drain-to-source voltage `VDS` is swept, for several gate-to-source voltages `VGS`.

![NMOS output waveform](images/1_waveform.png)

### 1.1 Identifying the operating regions

For a long-channel NMOS there are three regions:

1. **Cutoff:** the transistor is off because VGS is below the threshold voltage.
2. **Linear (triode):** the transistor is on and behaves approximately like a voltage-controlled resistor.
3. **Saturation:** in the ideal long-channel model the drain current becomes approximately independent of VDS.

Define the gate overdrive:

```
VGT = VGS − VT
```

| Region | Condition (enhancement-mode NMOS) |
|---|---|
| Cutoff | `VGS ≤ VT` |
| Linear | `VGS > VT` and `0 ≤ VDS < VGS − VT` |
| Saturation | `VGS > VT` and `VDS ≥ VGS − VT` |

The long-channel equations (ignoring channel-length modulation) are:

```
Linear:       ID = μn · Cox · (W/L) · [ (VGS − VT)·VDS − VDS²/2 ]
Saturation:   ID = (1/2) · μn · Cox · (W/L) · (VGS − VT)²
```

With the gain factor `kn = μn · Cox · (W/L)`:

```
ID,sat = (kn / 2) · VGT²
```

In the ideal long-channel model, the saturation current is **quadratic** in the gate overdrive.

### 1.2 Estimating the threshold voltage from the transfer curve

VT can be estimated from the ID-versus-VGS transfer characteristic:

1. Draw a tangent along the steepest, approximately straight part of the ID-VGS curve.
2. Extend the tangent down to the VGS axis.
3. The intercept on the VGS axis is the estimate of VT.

The value read in this session was approximately:

```
VT ≈ 0.77 V
```

This is an approximate graphical estimate. It depends on where the tangent is drawn, on the drain voltage, and on the device model.

**Caveat:** a straight-line extrapolation is most meaningful when ID is really linear in VGS, as in a velocity-saturated short-channel device or at very small VDS. For a long-channel device in saturation, `ID ∝ (VGS − VT)²`, and a tangent at some point `VGS0` crosses the axis at `(VGS0 + VT)/2`, which is **above** the true VT. For such devices, plotting `√ID` against VGS gives a straight line whose intercept is VT.

---

## 2. Comparing a larger-node and a lower-node MOSFET

Next, the transistor dimensions are changed to:

```
W = 0.39 µm
L = 0.15 µm
W/L = 0.39 / 0.15 = 2.6
```

The question is what happens to the current when the **W/L ratio stays about the same** but the device is made smaller. (For reference, the Day 1 device had W = 5 µm and L = 2 µm, so W/L = 2.5. Fill in the W and L of your larger-node device here.)

In the long-channel square-law model, `ID` is proportional to W/L, so an equal W/L suggests a similar current. This expectation fails for shorter channels because of **short-channel effects**, mainly **velocity saturation**.

![Waveform comparison](images/2_waveform_compare.png)

- **Left graph (LHS):** larger-node (longer-channel) device.
- **Right graph (RHS):** lower-node (shorter-channel) device.

### 2.1 Observation 1: quadratic dependence in the larger-node device

For a long-channel MOSFET in saturation:

```
ID,sat = (1/2) · μn · Cox · (W/L) · (VGS − VT)²      so      ID,sat ∝ (VGS − VT)²
```

In the LHS graph the saturated parts of the curves show this quadratic behaviour: the gap between successive VGS curves **grows** as VGS increases.

### 2.2 Observation 2: quadratic becomes approximately linear

In the short-channel device, the low-VGS curves may still look roughly quadratic. As VGS increases, the upper curves become more nearly **linear** in VGS, and the gap between them becomes nearly **uniform**. The square law no longer describes the device at high gate overdrive. The reason is **velocity saturation**.

Peak currents read from the waveforms (at the highest VGS):

| Device | Peak current |
|---|---|
| LHS, larger node | about 375 µA |
| RHS, lower node | about 200 µA |

Although the W/L ratios are similar, the shorter device gives less current than the long-channel square law would predict (section 7 explains why).

---

## 3. ID-VGS characteristics at constant VDS

Now plot drain current against gate voltage with VDS held constant.

![ID versus VGS at constant VDS](images/3_constant_vds.png)

- **LHS (larger node):** the ID-VGS relationship is clearly quadratic over the observed range.
- **RHS (shorter channel):** the relationship is more nearly linear at higher VGS.

This supports the previous observation: the square-law model works well for the longer device, while velocity saturation changes the dependence in the shorter one.

---

## 4. Velocity saturation

### 4.1 Carrier velocity at low electric field

At low field, the drift velocity of the carriers is proportional to the electric field:

```
vn = μn · E            (electrons, magnitudes)
E  = −dV(x)/dx         (lateral field along the channel)
```

where `vn` is the electron drift velocity, `μn` the electron mobility and `E` the lateral electric field. In this regime, doubling the field doubles the velocity.

### 4.2 What happens at high electric field?

Velocity does not keep rising forever. At high field, scattering dominates and the carrier velocity approaches a limit, the **saturation velocity** `vsat`.

So the velocity-versus-field graph has two parts:

1. **Low field:** velocity rises approximately linearly with field.
2. **High field:** velocity levels off near `vsat` and changes very little with more field.

![Velocity versus electric field](images/4_vel_sat_graph.png)

The **critical field** `Ec` marks the transition. A commonly used compact description (as in standard CMOS textbooks) is:

```
vn = μn · E / (1 + E/Ec)        for E ≤ Ec
vn = vsat                       for E ≥ Ec
Ec = 2 · vsat / μn              (so that the two expressions meet at E = Ec)
```

A simpler piecewise picture, `vn = μn·E` below `Ec` and `vn = vsat` above, would give `Ec = vsat/μn`. The factor of 2 comes from the smooth form above, so use the convention that your lecture slide uses, and do not mix the two.

### 4.3 Why velocity saturation affects short-channel devices

The field along the channel is roughly the voltage drop divided by the length:

```
E ≈ V / L
```

For a shorter channel, the same voltage creates a **larger field**. A short-channel MOSFET therefore reaches the high-field region at a **lower voltage** than a long-channel one. The carriers hit `vsat` early, and raising VGS further does not raise the current in the square-law way.

This explains the more nearly linear ID-VGS curve of the short device and its lower current compared with the square-law prediction.

---

## 5. Drain-current model including velocity saturation

The long-channel model assumes `vn ∝ E` all along the channel. That is not true in a short channel at high field. Using the velocity expression of section 4.2 in the current derivation (Day 1, section 4.3) gives a reduced-mobility form of the linear-region equation:

```
ID = [ μn · Cox / (1 + VDS/(Ec·L)) ] · (W/L) · [ (VGS − VT)·VDS − VDS²/2 ]
```

| Symbol | Meaning |
|---|---|
| `μn` | Low-field electron mobility |
| `Cox` | Gate-oxide capacitance per unit area |
| `W`, `L` | Channel width, channel length |
| `Ec` | Critical electric field |
| `Ec · L` | The voltage drop along the channel at which velocity saturation sets in |

The term `1 + VDS/(Ec·L)` shows the effect clearly: the shorter `L` is, the smaller `Ec·L` becomes, and the more the current is reduced.

This expression is awkward to use across all regions. To simplify the analysis, the next section uses a **unified model**.

---

## 6. A unified drain-current model

Define the gate overdrive as:

```
VGT = VGS − VT
```

(`VGT` is the overdrive voltage, not the threshold voltage.)

Define the smallest of three voltages:

```
Vmin = min( VGT , VDS , VDSAT )
```

where `VDSAT` is the technology-dependent saturation voltage at which velocity saturation takes over. In the standard textbook treatment it is:

```
VDSAT = VGT / (1 + VGT/(Ec·L))
```

(so for a long channel, `Ec·L` is large and `VDSAT ≈ VGT`; for a short channel, `VDSAT` is smaller than `VGT`). Check the exact form against your lecture slide.

The **unified equation** is:

```
ID = kn · [ VGT·Vmin − Vmin²/2 ] · (1 + λ·VDS)
```

with `kn = μn · Cox · (W/L)` and `λ` the channel-length modulation parameter. Picking the smallest of the three voltages selects the region.

### 6.1 Case 1: VGT is the minimum

```
Vmin = VGT
ID   = kn · [ VGT² − VGT²/2 ] · (1 + λ·VDS)
ID   = (kn/2) · VGT² · (1 + λ·VDS)
```

This is the familiar **saturation** equation with channel-length modulation.

### 6.2 Case 2: VDS is the minimum

```
Vmin = VDS
ID   = kn · [ VGT·VDS − VDS²/2 ] · (1 + λ·VDS)
```

This is the **linear (resistive)** equation, with a first-order channel-length-modulation factor.

### 6.3 Case 3: VDSAT is the minimum

```
Vmin = VDSAT
ID   = kn · [ VGT·VDSAT − VDSAT²/2 ] · (1 + λ·VDS)
```

This is the **velocity-saturated** region. It is not the same as the square-law saturation of case 1.

### 6.4 Operating regions

| Device | Regions used in this module |
|---|---|
| Long-channel MOSFET (roughly L > 250 nm) | 1. Cutoff, 2. Linear, 3. Saturation |
| Short-channel MOSFET (roughly L < 250 nm) | 1. Cutoff, 2. Linear, 3. Saturation, 4. Velocity saturation |

The 250 nm boundary is the approximate classification used in this lecture. It is not a universal limit for every technology.

The unified expression is a simplified teaching model. Real compact models (such as those in the SKY130 files) have many more terms.

---

## 7. Why can the lower-node device have a smaller current?

In long-channel saturation, `ID` depends on `VGT²` and on `W/L`. In velocity saturation, the picture changes:

- Carriers move at about `vsat` along the channel, so the current is limited by how many carriers pass per second, not by how strongly the field accelerates them.
- To first order, the current in full velocity saturation is roughly `vsat · Cox · W · (VGT − VDSAT/2)`. It is roughly **linear in VGT** and scales with **W**, not with W/L.

So when a device is shrunk with W/L held constant, the absolute width W also gets smaller. The long-channel formula predicts the same current, but in velocity saturation the current follows W, so the smaller device delivers less. In addition, the shorter channel hits velocity saturation earlier because of its higher field.

This matches the waveform comparison:

| Device | Peak current |
|---|---|
| Larger node | about 375 µA |
| Lower node | about 200 µA |

These are approximate values from `2_waveform_compare`. Differences in other model parameters between the two devices (mobility, oxide thickness, threshold) also contribute.

---

## 8. CMOS inverter: MOSFET as a switch

Now we move from single MOSFETs to the CMOS inverter. First we need to see how NMOS and PMOS act as switches.

### 8.1 MOSFET as a switch

A MOS transistor turns on when the magnitude of its gate-to-source voltage exceeds the magnitude of its threshold.

| Device | OFF | ON |
|---|---|---|
| NMOS | `VGS < VTn` | `VGS > VTn` |
| PMOS (signed VGS) | `VGSp > VTp` (VTp is negative) | `VGSp < VTp` |

For a PMOS it is often easier to use the source-to-gate voltage: the PMOS is ON when `VSGp > |VTp|`.

In the ideal-switch picture, an OFF transistor has infinite resistance and an ON transistor has a finite on-resistance. A real MOSFET does not become a perfect short circuit. Its finite resistance shapes the output transition and therefore the cell delay.

### 8.2 CMOS inverter structure

- A **PMOS** between VDD and the output (the **pull-up** network).
- An **NMOS** between the output and ground VSS (the **pull-down** network).
- Both gates tied together to the input `Vin`.
- The output node drives a load capacitance `CL`.

![CMOS inverter](images/5_inverter.png)

### 8.3 Gate voltages of the two transistors

With `VSS = 0 V`:

```
NMOS:   VGSn = Vin − VSS = Vin
PMOS:   VGSp = Vin − VDD          (signed)
        VSGp = VDD − Vin          (source-to-gate form)
```

### 8.4 Case 1: input LOW (Vin = 0)

```
NMOS:   VGSn = 0 − 0   = 0 V         → OFF (below its positive threshold)
PMOS:   VGSp = 0 − VDD = −VDD        → ON  (VGSp < VTp)
```

The PMOS connects VDD to the output, so `Vout ≈ VDD`. The output is **HIGH**.

### 8.5 Case 2: input HIGH (Vin = VDD)

```
NMOS:   VGSn = VDD − 0   = VDD       → ON
PMOS:   VGSp = VDD − VDD = 0 V       → OFF
```

The NMOS connects the output to ground, so `Vout ≈ 0 V`. The output is **LOW**.

### 8.6 Equivalent resistance model

Represent the ON transistors by resistances: `Rp` for the PMOS and `Rn` for the NMOS, with the load `CL` at the output.

| Input | PMOS | NMOS | What happens at the output |
|---|---|---|---|
| LOW | ON (`Rp`) | OFF (open) | `CL` charges to VDD through `Rp` |
| HIGH | OFF (open) | ON (`Rn`) | `CL` discharges to ground through `Rn` |

These `R × CL` charge/discharge paths also explain cell delay. Follow the current directions and naming in the inverter screenshot.

---

## 9. Relating NMOS and PMOS characteristics

To derive the VTC graphically, start with the output characteristics of both transistors.

```
NMOS (VSS = 0):   VGSn = Vin            VDSn = Vout
PMOS (signed):    VGSp = Vin − VDD      VDSp = Vout − VDD
```

With the current reference directions used in the lecture:

```
IDSp = − IDSn
```

The minus sign is there because the PMOS and NMOS currents are defined in opposite directions.

![NMOS and PMOS characteristics](images/6_graph_1.png)

At the DC operating point, the same current flows through both devices, because they are in series between VDD and ground (and the gates draw no DC current).

---

## 10. Building the VTC from the transistor characteristics

The device graphs use device voltages (`VGS`, `VDS`). At the inverter level, the quantities of interest are `Vin`, `Vout` and the current through the inverter. We transform the PMOS curves so that they are expressed in terms of `Vin` and `Vout`.

### Step 1: PMOS gate voltage to input voltage

```
VGSp = Vin − VDD      →      Vin = VGSp + VDD
```

For example, sweep `VGSp` from 0 V to −2 V in 0.5 V steps (as in the lecture example) and compute `Vin = VGSp + VDD` for each curve. This relabels each PMOS curve by its input voltage.

![Step 1](images/step1.png)

### Step 2: PMOS drain voltage to output voltage

```
VDSp = Vout − VDD      →      Vout = VDSp + VDD
```

This shifts the PMOS voltage axis so that it reads as the inverter output voltage.

### Step 3: NMOS load curve

```
VGSn = Vin − VSS = Vin
VDSn = Vout − VSS = Vout
```

So the NMOS output characteristics can be read directly with `Vin` as the curve label and `Vout` on the horizontal axis. This is the NMOS **load curve**.

![NMOS load curve](images/load_curve.png)

### Step 4: Flip the PMOS current and superimpose

Because `IDSp = −IDSn`, the PMOS current is negative on the PMOS plot. Flip its sign (plot `−IDSp`) so it can be drawn on the same axes as `IDSn`. Then draw both sets of curves on the same `Vout` axis.

At the operating point the current balance holds:

```
|IDSp| = |IDSn|
```

For each input voltage `Vin`, the intersection of the NMOS curve and the PMOS curve for that `Vin` gives the output voltage `Vout`. Repeating this for many values of `Vin` gives:

```
Vout = f(Vin)
```

This graph is the CMOS inverter **voltage-transfer characteristic (VTC)**.

![Voltage-transfer characteristic](images/vtc.png)

### What to look for in the VTC (standard result)

| Input range | NMOS | PMOS | Output |
|---|---|---|---|
| `Vin` below `VTn` | Off | Linear | `Vout = VDD` |
| Slightly above `VTn` | Saturation | Linear | Just below VDD |
| Around the switching point | Saturation | Saturation | Very steep, `Vout` swings quickly |
| Higher | Linear | Saturation | Just above 0 V |
| `Vin` above `VDD − \|VTp\|` | Linear | Off | `Vout = 0 V` |

Check this against the lecture screenshot. The steep part is where the inverter has its highest gain, and the VTC is the basis for the noise margins and switching-threshold analysis that follow.

---

## 11. Day 2 takeaways

1. Long-channel NMOS output characteristics have cutoff, linear and saturation regions.
2. In the long-channel model, saturation current is proportional to the square of the gate overdrive.
3. Keeping W/L the same does not give the same current once the channel is short.
4. Short-channel devices show a nearly linear ID-VGS dependence at high VGS because of velocity saturation.
5. At low field, carrier velocity is proportional to the field: `vn = μn·E`.
6. At high field, carrier velocity saturates at `vsat`.
7. A short channel reaches the critical field at a lower voltage, because `E ≈ V/L`.
8. The unified model `Vmin = min(VGT, VDS, VDSAT)` covers the linear, square-law saturation and velocity-saturation branches.
9. A CMOS inverter has a PMOS pull-up and an NMOS pull-down.
10. Input LOW turns the PMOS on and makes the output HIGH. Input HIGH turns the NMOS on and makes the output LOW.
11. The VTC is obtained by transforming the PMOS curves to `Vin`/`Vout` axes, flipping the PMOS current and superimposing the NMOS curves.
12. The ON resistance and the load capacitance explain output transitions and cell delay.

---

## 12. Equation quick reference

```
Gate overdrive             VGT = VGS − VT
Gain factor                kn  = μn · Cox · (W/L)

Linear region              ID  = kn · [ VGT·VDS − VDS²/2 ]
Saturation (long channel)  ID  = (kn/2) · VGT²

Low-field velocity         vn  = μn · E
Critical field             Ec  = 2·vsat / μn     (smooth model; check your slide)
Field in the channel       E  ≈ V / L

Velocity-sat. linear model ID  = [ μn·Cox / (1 + VDS/(Ec·L)) ] · (W/L) · [ VGT·VDS − VDS²/2 ]
Saturation voltage         VDSAT = VGT / (1 + VGT/(Ec·L))

Unified model              ID   = kn · [ VGT·Vmin − Vmin²/2 ] · (1 + λ·VDS)
                           Vmin = min( VGT, VDS, VDSAT )

NMOS in the inverter       VGSn = Vin − VSS         VDSn = Vout − VSS
PMOS in the inverter       VGSp = Vin − VDD         VDSp = Vout − VDD
PMOS conversions           Vin  = VGSp + VDD        Vout = VDSp + VDD
Current balance            IDSp = − IDSn            |IDSp| = |IDSn|
```

> **Note:** the unified expression and the velocity-saturation approximation are simplified teaching models. Real SKY130 simulations use foundry compact models. Check the exact convention for `Ec` and `VDSAT` against your original lecture slide before using them in a calculation.
