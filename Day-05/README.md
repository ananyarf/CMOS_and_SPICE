# CMOS Circuit Design and Simulation: Day 5

> **Module:** Circuit Design and Simulation
> **Day:** 5
> **Focus:** Two more robustness checks for the CMOS inverter: (1) power-supply scaling and (2) device variation. This includes the ngspice control script for sweeping VDD, the gain, energy and delay trade-offs of a lower supply, and the effect of etching and oxide-thickness variation on Vm.

Screenshots referenced below go in an `images/` folder next to this README.

---

## Table of contents

1. [Robustness check 1: power-supply scaling](#1-robustness-check-1-power-supply-scaling)
2. [The simulation setup](#2-the-simulation-setup)
3. [The ngspice control script, explained](#3-the-ngspice-control-script-explained)
4. [Observations: the inverter still works at low VDD](#4-observations-the-inverter-still-works-at-low-vdd)
5. [Advantages of a lower supply](#5-advantages-of-a-lower-supply)
6. [Disadvantages of a lower supply](#6-disadvantages-of-a-lower-supply)
7. [Robustness check 2: device variation](#7-robustness-check-2-device-variation)
8. [Lab: strong PMOS and weak NMOS in SKY130](#8-lab-strong-pmos-and-weak-nmos-in-sky130)
9. [Day 5 takeaways](#9-day-5-takeaways)
10. [Equation quick reference](#10-equation-quick-reference)

---

## 1. Robustness check 1: power-supply scaling

In Day 3 and Day 4 we showed that the inverter keeps its behaviour when the transistor sizes change. A third thing to vary is the **supply voltage VDD**.

Supply voltage is scaled down in newer (nanometre) technologies. Smaller devices cannot tolerate high voltages, and a lower VDD saves power. Different technologies also need different voltages to work. So the question is: **does a CMOS inverter keep working at a lower VDD?** If its behaviour (a clean inverting VTC) does not change, that is another proof of robustness.

---

## 2. The simulation setup

| Item | Value |
|---|---|
| PMOS | W = 0.9375 µm (made wider than the NMOS to match the resistances, Day 3) |
| NMOS | W = 0.375 µm |
| Length (both) | L = 0.25 µm (so Wp/Lp = 3.75, Wn/Ln = 1.5, a ratio of 2.5) |
| Starting VDD | 2.5 V |
| Supply sweep | VDD reduced in steps of 0.5 V: 2.5, 2.0, 1.5, 1.0, 0.5 V (5 runs) |
| Input sweep | `Vin` from 0 to 2.5 V in 0.01 V steps, repeated for every VDD |

The goal is to overlay the five VTCs and see whether the inverter behaviour is unchanged.

---

## 3. The ngspice control script, explained

Inside the `.control ... .endc` block, ngspice can run **scripts** with variables, loops and commands. (This is ngspice's own control language, not Tcl.) We use it to repeat the DC sweep for several supply values automatically, instead of editing the netlist and rerunning by hand.

### 3.1 Netlist and script

```spice
.LIB "tsmc_025um_model.mod" CMOS_MODELS

M1 out in vdd vdd pmos W=0.9375u L=0.25u
M2 out in 0   0   nmos W=0.375u  L=0.25u
Cload out 0 10f
Vdd vdd 0 2.5
Vin in  0 2.5

.control
let powerSupply = 2.5
let voltageSupplyVariation = 0
alter Vdd = $&powerSupply

dowhile voltageSupplyVariation < 5
    dc Vin 0 2.5 0.01
    let powerSupply = powerSupply - 0.5
    alter Vdd = $&powerSupply
    let voltageSupplyVariation = voltageSupplyVariation + 1
end

plot dc1.out vs in dc2.out vs in dc3.out vs in dc4.out vs in dc5.out vs in xlabel 'Vin (V)' ylabel 'Vout (V)' title 'Inverter VTC for VDD = 2.5, 2.0, 1.5, 1.0, 0.5 V'
.endc
.end
```

(`Cload = 10f` is the value from Day 3. Use the value from your own deck.)

### 3.2 Line-by-line explanation

| Line | Meaning |
|---|---|
| `let powerSupply = 2.5` | `let` creates (assigns) a variable. `powerSupply` holds the current VDD value, starting at 2.5 V. |
| `let voltageSupplyVariation = 0` | A loop counter that counts how many supply values we have simulated. |
| `alter Vdd = $&powerSupply` | `alter` changes a parameter of an existing circuit element after the netlist has been read. Here it sets the value of the source `Vdd` to the current `powerSupply`. The `$&` in front of the variable name tells ngspice to substitute the variable's numeric value into the command. |
| `dowhile voltageSupplyVariation < 5` | Start a loop. The loop body repeats **while** the counter is less than 5, so it runs 5 times (counter = 0, 1, 2, 3, 4). |
| `dc Vin 0 2.5 0.01` | Run a DC sweep of the input at the present supply. Each `dc` run creates a new plot: `dc1`, `dc2`, ... `dc5`. |
| `let powerSupply = powerSupply - 0.5` | Lower the supply by 0.5 V for the next run. |
| `alter Vdd = $&powerSupply` | Apply the new value to the `Vdd` source. |
| `let voltageSupplyVariation = voltageSupplyVariation + 1` | Increase the counter. Without this the loop would never end. |
| `end` | End of the loop body. |
| `plot dc1.out vs in ...` | Plot the output of each run (`dcN.out`) against the input `in`. All five curves appear in one graph. |
| `xlabel`, `ylabel`, `title` | Labels and a title for the plot. |

### 3.3 Trace of the loop

| Pass | VDD used by `dc` | Plot name | Then the script sets VDD to |
|---|---:|---|---:|
| 1 | 2.5 V | `dc1` | 2.0 V |
| 2 | 2.0 V | `dc2` | 1.5 V |
| 3 | 1.5 V | `dc3` | 1.0 V |
| 4 | 1.0 V | `dc4` | 0.5 V |
| 5 | 0.5 V | `dc5` | 0.0 V (after the last pass; not used) |

Note that the first `alter` before the loop is what sets the supply for pass 1, and each `alter` inside the loop prepares the next pass.

Two practical remarks:

- The input sweep goes up to 2.5 V even when VDD is only 0.5 V, so for the lower supplies the gate voltage exceeds the supply, which a real circuit would not see. For cleaner plots, sweep up to the present supply with `dc Vin 0 $&powerSupply 0.01`.
- The library line (`.LIB`) goes in the netlist as usual. The script only changes the supply value.

![All supply curves](images/all_supply.png)

---

## 4. Observations: the inverter still works at low VDD

The overlaid curves show that the inverter keeps inverting down to **0.5 V**: low input gives high output, high input gives low output, and the transition stays in the middle of the supply range (Vm scales with VDD). The shape of the VTC does not change, only its scale. This supports the idea that the CMOS inverter is **robust to supply scaling**.

Two points to keep in mind when reading this result:

- This is a **static (DC)** result. It says the logic levels are correct in the steady state. It says nothing about how fast the output reaches them (see section 6).
- Typical thresholds in a 0.25 µm process are around 0.4 V (check your model file). When VDD is below `VTn + |VTp|`, there is no input range where both transistors are strongly ON. The short-circuit current at Vm is then very small, and the inverter operates in the weak-inversion (subthreshold) region around the transition.

---

## 5. Advantages of a lower supply

### 5.1 Gain

Gain is the change in output voltage per change in input voltage: `gain = dVout/dVin`. The steepest part of the VTC, near Vm, gives the peak gain.

At a lower supply the transistors are close to their thresholds around Vm and operate in weak inversion, where the current changes exponentially with the gate voltage. The transition therefore tends to become steeper compared with the supply, so the peak gain increases.

SKY130 measurements from the lab (using the `gain1` curve, which is the gain of the first, 1.8 V supply, run):

```text
meas dc gain_at_1_8 FIND gain1 AT=1.8
gain_at_1_8 = -1.122807e-05

meas dc gain_at_0_8 FIND gain1 AT=0.8
gain_at_0_8 = -3.299556e+00
```

Interpretation of these two numbers:

- At `Vin = 1.8 V` (input at the supply), the output is saturated at the low rail, so the slope is essentially zero (−1.1 × 10⁻⁵).
- At `Vin = 0.8 V` (close to the transition), the slope is −3.3, so the inverter is amplifying.

> **Check before publishing:** both measurements above read the **same curve** (`gain1`) at two different input voltages. They show that gain is near zero outside the transition and large inside it, but they do **not** compare different supplies. To compare supplies, find the peak gain of each run:
>
> ```text
> setplot dc1
> let gain1 = deriv(v(out)) / deriv(v(in))
> meas dc gmax1 MIN gain1
> ```
>
> Repeat with `dc2`, `dc3`, and so on (`gmax2`, `gmax3`, ...). The most negative value is the peak gain magnitude. Then compare them, and delete this note.

### 5.2 Energy

The energy stored on the load capacitor when it is charged to VDD is:

```
E = (1/2) · CL · VDD²
```

For `CL = 50 fF`:

```
At VDD = 1.8 V:   E = 0.5 × 50 fF × (1.8)² = 81 fJ
At VDD = 0.8 V:   E = 0.5 × 50 fF × (0.8)² = 16 fJ
```

```
Reduction = (81 − 16) / 81 = 80.25 %          (equal to 1 − (0.8/1.8)²)
```

So lowering the supply from 1.8 V to 0.8 V cuts the ideal dynamic switching energy by about **80 %**. Energy and power depend on the **square** of the supply, so even a modest drop in VDD saves a lot. (Per full charge-discharge cycle the supply provides `CL·VDD²`, half of it stored and half dissipated, but the ratio between the two supplies is the same.) The dynamic power is `P = α · CL · VDD² · f`, where α is the activity factor and f is the clock frequency.

### Summary of the advantages

1. **Higher gain** near the transition (check with the peak-gain measurement above).
2. **Much lower energy and power**, proportional to VDD².

---

## 6. Disadvantages of a lower supply

### 6.1 Performance (delay)

At a high supply the rise and fall delays are almost equal and small. At a low supply the drive current of both transistors falls sharply, because the gate overdrive `VDD − VT` becomes small. A first-order model of the delay is:

```
td  ∝  CL · VDD / ( VDD − VT )^α          (α between 1 and 2, depending on velocity saturation)
```

As VDD approaches VT, the denominator goes to zero and the delay grows very fast. Two consequences:

- **The output may not complete its swing in the time available.** In a clocked circuit with a fixed period, the load may not be fully charged to VDD or fully discharged to 0 V before the next transition, so the gate does not operate properly. This is a performance impact.
- **Rise and fall delays diverge.** NMOS and PMOS have different thresholds and mobilities, and they react differently when the overdrive is small, so the symmetry we set up with the 2.5× PMOS width is lost.

### 6.2 Smaller noise margins (additional point)

The noise margins from Day 4 scale roughly with VDD. At 0.5 V the absolute margins are only a few tenths of a volt (or less), so the circuit is more sensitive to crosstalk and glitches.

### Summary of the trade-off

| Lower VDD | Effect |
|---|---|
| Energy and power | Large reduction (about VDD²) |
| Gain near the transition | Higher |
| Delay | Increases strongly as VDD approaches VT |
| Rise/fall symmetry | Degrades |
| Noise margin | Smaller in absolute terms |

So the supply is chosen as a compromise between energy and performance.

---

## 7. Robustness check 2: device variation

Real transistors never match the drawn dimensions exactly. Even on one die, nominally identical transistors differ. A robust inverter should still work when its devices vary.

### 7.1 Source (a): etching process variation

**Etching** is the fabrication step that removes material (silicon, poly-silicon or oxide) from the regions not protected by a patterned mask, so that the drawn shapes are transferred onto the wafer. The gate length L and the width W of a transistor are defined by this patterning and etching.

Etching is never perfect. The process can over-etch or under-etch, and edges come out rounded or rough instead of straight. The fabricated `W` and `L` therefore differ from the drawn values, by a few nanometres. In a short-channel device a few nanometres is a large fraction of L, so the effect is stronger for smaller nodes.

The drain current depends on the geometry:

```
ID = (1/2) · μn · Cox · (W/L) · (VGS − VT)²
```

So an error in W or L changes ID directly. For example, with L shrunk by 10 % (say from 0.15 µm to 0.135 µm), ID rises by about 1/0.9 = 11 %. A shorter L also lowers VT through short-channel effects.

### 7.2 Source (b): oxide thickness variation

The **gate oxide** is the thin insulating layer (SiO₂ or a high-k material) between the gate and the channel. Its thickness `tox` is only a few nanometres, and it is grown or deposited across the whole wafer. The thickness may not be perfectly uniform: it can differ across the wafer, between dies, and between nearby transistors.

The oxide capacitance per unit area is:

```
Cox = εox / tox
```

and the drain current is proportional to `Cox`. So:

```
ΔID/ID  ≈  ΔCox/Cox  =  − Δtox/tox
```

A 10 % thicker oxide gives about 10 % smaller `Cox` and therefore about 10 % less current. A thicker oxide also raises the threshold voltage (VT depends on `Cox` through the body and fixed-charge terms), which lowers the current further. A thinner oxide gives more current but more gate leakage (tunnelling) and lower reliability. The gate has less control over the channel where the oxide is thick, and the same inverter then drives its load more slowly.

Other sources exist as well (random dopant fluctuation, line-edge roughness), but etching and oxide thickness are the two covered here.

### 7.3 Representing variation: strong and weak devices

Each variation changes the **strength** (drive current, equivalently resistance) of a transistor. To test the worst cases, we make the PMOS and NMOS strongly unequal. The nominal inverter has `Wp = 0.9375 µm` and `Wn = 0.375 µm`. Two extremes:

| Case | Wp | Wn | Wp/Wn | Meaning |
|---|---:|---:|---:|---|
| Nominal | 0.9375 µm | 0.375 µm | 2.5 | Designed ratio |
| Strong PMOS, weak NMOS | 1.875 µm | 0.375 µm | 5 | PMOS resistance low, NMOS resistance high |
| Weak PMOS, strong NMOS | 0.375 µm | 1.875 µm | 0.2 | PMOS resistance high, NMOS resistance low |

These correspond to the **process corners** where one device type is fast and the other slow. A wider transistor has a lower resistance, so it is "stronger".

Expected effect on the switching threshold (from Day 3, `Vm ≈ r · VDD / (1 + r)`, where `r` is the PMOS-to-NMOS drive-strength ratio):

- **Strong PMOS, weak NMOS:** `r` increases, so Vm moves **up** (towards VDD).
- **Weak PMOS, strong NMOS:** `r` decreases, so Vm moves **down** (towards 0).

If the inverter is robust, Vm should move only a small amount, and the VTC should keep its sharp inverting shape.

---

## 8. Lab: strong PMOS and weak NMOS in SKY130

### 8.1 Netlist: `day5_inv_devicevariation_wp7_wn042.spice`

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=7 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.42 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 1.8V

*simulation commands
.op
.dc Vin 0 1.8 0.01

.control
run
setplot dc1
display
.endc

.end
```

| Item | Value |
|---|---|
| PMOS | W = 7 µm, L = 0.15 µm |
| NMOS | W = 0.42 µm, L = 0.15 µm |
| Wp/Wn | 7 / 0.42 = 16.7 |
| Compare with the nominal ratio of Day 3 | 0.84 / 0.36 = 2.33 |

This is an extreme "strong PMOS, weak NMOS" case, about 7 times the nominal ratio.

### 8.2 Result

```text
meas dc VM WHEN v(out)=v(in) CROSS=1
VM = 9.882076e-01
```

```
Vm = 0.988 V           (VDD/2 = 0.9 V)
```

![Device variation lab](images/lab_2.png)

### 8.3 Interpretation

- **Small shift despite a huge change:** the width ratio changed by about 7× (2.33 to 16.7), yet Vm moved only from **0.877 V** (Day 3, `Wp = 0.84`, `Wn = 0.36`) to **0.988 V**, a shift of about 0.11 V, which is about 6 % of VDD.
- **Direction is as expected:** a stronger PMOS pushes Vm up.
- **Why it is so insensitive:** `Vm ≈ r·VDD/(1+r)` flattens out for large `r`. The sensitivity is `ΔVm/Vm = (Δr/r)/(1+r)`, which shrinks as `r` grows (Day 3). A large PMOS-to-NMOS ratio sits on the flat part of the curve.
- **Conclusion:** even with an extreme, unrealistic variation in device strength, the inverter's switching threshold stays close to the middle of the supply. The inverter is robust to device variation.

Only Vm was measured here. A strong PMOS also changes the rise and fall delays (the rise gets much faster, while the large PMOS adds capacitance), so the delays and noise margins of this case would be worth measuring in the same way as in Days 3 and 4.

---

## 9. Day 5 takeaways

1. Supply scaling is another robustness test: the inverter should keep working at lower VDD.
2. In ngspice, `let` creates variables, `alter` changes a source value after the netlist is read, `$&var` inserts a variable's value, and `dowhile ... end` repeats commands. Each `dc` run is stored in its own plot (`dc1`, `dc2`, ...).
3. The inverter still inverts down to 0.5 V in the 0.25 µm example, and the VTC shape is preserved (a static result).
4. Advantages of a lower VDD: higher gain near the transition and much lower energy (`E = ½·CL·VDD²`, an 80 % reduction from 1.8 V to 0.8 V).
5. Disadvantages: delay grows sharply as VDD approaches VT, the output may not finish its swing in time, rise and fall delays diverge, and noise margins shrink.
6. Device variation comes from etching (W and L change) and oxide thickness (Cox and VT change). `ID` depends on all of these.
7. Strong and weak PMOS/NMOS cases test the extremes. In the SKY130 lab (`Wp/Wn = 16.7`), Vm moved only to 0.988 V.
8. The inverter is robust to supply scaling and to device variation, which is why static CMOS is so widely used.

---

## 10. Equation quick reference

```
Dynamic energy on the load     E = (1/2) · CL · VDD²
Dynamic power                  P = α · CL · VDD² · f
Energy ratio of two supplies   E2 / E1 = ( VDD2 / VDD1 )²

First-order delay              td ∝ CL · VDD / ( VDD − VT )^α        (α between 1 and 2)

Drain current                  ID = (1/2) · μn · Cox · (W/L) · (VGS − VT)²
Oxide capacitance              Cox = εox / tox
Sensitivity of ID              ΔID/ID ≈ ΔW/W − ΔL/L + ΔCox/Cox,    ΔCox/Cox = − Δtox/tox

Switching threshold            Vm ≈ r · VDD / (1 + r),     r = ( kp · VDSATp ) / ( kn · VDSATn )
Sensitivity of Vm              ΔVm/Vm = ( Δr/r ) / ( 1 + r )
Gain                           gain = dVout / dVin
```
