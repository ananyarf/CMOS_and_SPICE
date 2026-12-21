# CMOS Circuit Design and Simulation: Day 4

> **Module:** Circuit Design and Simulation
> **Day:** 4
> **Focus:** Noise margins of a CMOS inverter: VOH, VOL, VIH, VIL, why the slope is −1 at VIL and VIH, NMH and NML, how sizing changes them, and measuring them in ngspice with SKY130.

Screenshots referenced below go in an `images/` folder next to this README.

---

## Table of contents

1. [Why do we need noise margins?](#1-why-do-we-need-noise-margins)
2. [Ideal vs. real inverter VTC](#2-ideal-vs-real-inverter-vtc)
3. [Defining VOH, VOL, VIH and VIL](#3-defining-voh-vol-vih-and-vil)
4. [Why the slope is −1 at VIL and VIH](#4-why-the-slope-is-1-at-vil-and-vih)
5. [Why VOL < VIL and VOH > VIH](#5-why-vol--vil-and-voh--vih)
6. [Noise margins NML and NMH](#6-noise-margins-nml-and-nmh)
7. [Noise margins vs. PMOS sizing (lecture table)](#7-noise-margins-vs-pmos-sizing-lecture-table)
8. [Lab: measuring noise margins in ngspice (SKY130)](#8-lab-measuring-noise-margins-in-ngspice-sky130)
9. [Day 4 takeaways](#9-day-4-takeaways)
10. [Equation quick reference](#10-equation-quick-reference)

---

## 1. Why do we need noise margins?

Noise margin measures how much **unwanted voltage noise** a logic signal can tolerate before the next gate reads it as the wrong logic value. The noise typically comes from:

- **Crosstalk:** a neighbouring wire that switches couples a voltage bump onto a quiet net through the coupling capacitance between the wires.
- **Glitches:** short unwanted pulses, for example from hazards in combinational logic or from supply and ground bounce.

Suppose a net should stay at logic 0 but a glitch makes a bump on it. If the bump stays small enough, the next gate still sees a 0 and nothing happens. If the bump is large, the next gate may see a 1 and the circuit fails. The noise margin tells us how large "small enough" is.

---

## 2. Ideal vs. real inverter VTC

An inverter gives output 1 for input 0, and output 0 for input 1.

- **Ideal inverter:** the output switches abruptly at `Vin = VDD/2`. The VTC is a step, and the slope at the switching point is infinite.
- **Real inverter:** the output changes gradually. The transition has a **finite slope** (gain) and the switching threshold `Vm` (where `Vin = Vout`) is only near VDD/2, depending on sizing (Day 3).

For analysis, the real VTC is approximated by straight lines (a piecewise-linear VTC): a flat high level, a steep falling line in the middle, and a flat low level. The points where this approximation changes from flat to steep are the **VIL** and **VIH** points defined next.



---

## 3. Defining VOH, VOL, VIH and VIL

| Symbol | Name | Meaning |
|---|---|---|
| `VOH` | Output high voltage | The output voltage when the output is a logic 1 (for CMOS, equal to VDD) |
| `VOL` | Output low voltage | The output voltage when the output is a logic 0 (for CMOS, close to 0 V) |
| `VIL` | Input low voltage | The **highest** input voltage that is still recognized as a logic 0 |
| `VIH` | Input high voltage | The **lowest** input voltage that is still recognized as a logic 1 |

`VIL` and `VIH` are defined on the VTC as the two points where the slope is −1:

```
VIL :  dVout/dVin = −1      (on the low-input side, before Vm)
VIH :  dVout/dVin = −1      (on the high-input side, after Vm)
```

The input range between `VIL` and `VIH` is the **undefined (forbidden) region**: the gate may interpret the input as either 0 or 1, so no signal should be left there.

```
0 ......... VIL ......... Vm ......... VIH ......... VDD
   logic 0     undefined region          logic 1
```

These four voltages are part of a gate's **specification** (datasheet / library characterization).

---

## 4. Why the slope is −1 at VIL and VIH

The slope of the VTC, `dVout/dVin`, is the **gain** of the inverter. It is negative because the inverter inverts.

- Where `|gain| < 1` (the flat parts, `Vin < VIL` and `Vin > VIH`): a change at the input produces a **smaller** change at the output. Noise is attenuated and the logic level is restored towards VOH or VOL.
- Where `|gain| > 1` (the steep middle part between VIL and VIH): a small change at the input produces a **larger** change at the output. Noise is amplified, and the output is not a reliable logic level.

So `gain = −1` is exactly the boundary between "noise gets suppressed" and "noise gets amplified". That is why the points with slope −1 define the largest input range that is still safely recognized as a clean 0 or 1.

---

## 5. Why VOL < VIL and VOH > VIH

Gates are chained: the output of one gate drives the input of the next. For the next gate to read a logic 0 correctly, the driving gate's output low level must be **below** the next gate's `VIL`:

```
VOL < VIL        and        VOH > VIH
```

The full ordering along the voltage axis is:

```
VOL  <  VIL  <  Vm  <  VIH  <  VOH
```

If this were violated (for example, `VOL > VIL`), a gate's own output would land in the undefined region of the next gate and the logic would not work. The gap between these levels is the margin we have for noise, defined next.

---

## 6. Noise margins NML and NMH

```
NML = VIL − VOL          (noise margin low)
NMH = VOH − VIH          (noise margin high)
```

| Margin | Applies when the net is at | Tolerated noise |
|---|---|---|
| `NML` | logic 0 (`VOL`) | A positive bump up to `NML` in height |
| `NMH` | logic 1 (`VOH`) | A negative dip up to `NMH` in depth |

![Noise margin diagram](images/noise_margin.png)

### 6.1 What happens to a bump on a net that should be 0

A net sits at `VOL`. A glitch adds a bump of height `h`:

| Bump | Level reached | Result |
|---|---|---|
| `h ≤ NML` | stays below `VIL` | Next gate still reads 0. No problem. |
| `NML < h` and level between `VIL` and `VIH` | undefined region | **Unsafe.** The result is unpredictable. |
| level above `VIH` | recognized as a high | The next gate sees a 1: a **logic error** that can propagate. |

The same applies to a net at logic 1 with a downward dip, using `NMH`, `VIH` and `VIL` mirrored.

A larger noise margin means a more robust design, because it tolerates bigger glitches and more crosstalk.

**Ideal case:** with Vm at VDD/2 and a very sharp VTC, `NML = NMH ≈ VDD/2`. Real inverters have smaller margins, because the real transition is gradual.

---

## 7. Noise margins vs. PMOS sizing (lecture table)

This table repeats the Day 3 experiment (PMOS `Wp/Lp = x · Wn/Ln`) and adds the noise margins. It comes from the lecture video (the 0.25 µm example).

| Wp/Lp | NMH (V) | NML (V) | Vm (V) |
|---|---:|---:|---:|
| 1 × Wn/Ln | 0.30 | 0.30 | 0.99 |
| 2 × Wn/Ln | 0.35 | 0.30 | 1.20 |
| 3 × Wn/Ln | 0.40 | 0.30 | 1.25 |
| 4 × Wn/Ln | 0.42 | 0.27 | 1.35 |
| 5 × Wn/Ln | 0.42 | 0.27 | 1.40 |

![Noise margin table](images/nm_table.png)

### Insights from the table

1. **Margins stay positive and similar over a wide range of sizing.** NMH is 0.30 to 0.42 V and NML is 0.27 to 0.30 V from 1× to 5×. Vm moves by 0.41 V, but the margins move much less. This supports Day 3's conclusion that the CMOS inverter is **robust** to W/L changes.
2. **Sizing mostly shifts the margin from one side to the other.** NMH + NML is 0.60, 0.65, 0.70, 0.69 and 0.69 V. Beyond 3× the total does not improve, so a wider PMOS does not buy more total margin.
3. **3× gives the largest total margin (0.70 V)**, while 2× is the point of nearly equal rise and fall delay (Day 3). A PMOS in the 2× to 3× range therefore balances delay and noise margin.
4. **Larger than 3× is not worthwhile.** The margins no longer improve, but the PMOS area and its input capacitance keep growing (and the fall delay slowly increases, as seen in Day 3).
5. **Margins are not symmetric.** One side always has the smaller margin, and the smaller of NML and NMH limits the noise tolerance of the net.



---

## 8. Lab: measuring noise margins in ngspice (SKY130)

### 8.1 Netlist: `day4_inv_noisemargin_wp1_wn036.spice`

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=1 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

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
| PMOS | W = 1 µm, L = 0.15 µm |
| NMOS | W = 0.36 µm, L = 0.15 µm |
| Wp/Wn | 1 / 0.36 = 2.78 |
| Load | 50 fF |
| VDD | 1.8 V |
| Sweep | `Vin` from 0 to 1.8 V in 0.01 V steps |

(As in Day 3, the widths must lie inside a model bin. These values work.)

### 8.2 Commands

```text
plot out vs in
let gain = deriv(v(out)) / deriv(v(in))
meas dc VIL WHEN gain=-1 FALL=1
meas dc VIH WHEN gain=-1 RISE=1
plot gain
meas dc VOH MAX v(out)
meas dc VOL MIN v(out)
let NML = VIL - VOL
let NMH = VOH - VIH
print VOH VOL NML NMH
```

| Command | What it does |
|---|---|
| `plot out vs in` | Plots the VTC. |
| `let gain = deriv(v(out))/deriv(v(in))` | Numerically differentiates the VTC. The result is the gain `dVout/dVin` at every sweep point. |
| `meas dc VIL WHEN gain=-1 FALL=1` | Finds the first point where the gain **falls** through −1 (going from near 0 down to a large negative value). That is `VIL`. |
| `meas dc VIH WHEN gain=-1 RISE=1` | Finds the first point where the gain **rises** back through −1 (coming back towards 0). That is `VIH`. |
| `plot gain` | Shows the gain curve: flat near 0, a deep negative dip around Vm, and the two −1 crossings. |
| `meas dc VOH MAX v(out)` | `VOH` is the maximum output voltage. |
| `meas dc VOL MIN v(out)` | `VOL` is the minimum output voltage. |
| `let NML = ...`, `let NMH = ...` | Compute the margins from the measured values. |



![ngspice noise margin lab](images/nm_lab.png)

### 8.3 Results

| Quantity | Value | How it was obtained |
|---|---:|---|
| `VIL` | 0.7436 V | gain = −1, falling crossing |
| `VIH` | 1.0036 V | gain = −1, rising crossing |
| `VOH` | 1.8000 V | maximum of `v(out)`, at `Vin = 0` |
| `VOL` | 6.16 × 10⁻⁷ V (about 0.6 µV) | minimum of `v(out)`, at `Vin = 1.8 V` |
| `NML = VIL − VOL` | 0.7436 V | |
| `NMH = VOH − VIH` | 0.7964 V | |

### 8.4 Interpreting the results

- **Rail-to-rail swing:** `VOH` equals VDD and `VOL` is essentially 0 V. The CMOS inverter drives the output fully to both rails, because in the steady state one transistor is always OFF and there is no resistive divider.
- **Ordering holds:** `VOL (0) < VIL (0.744) < VIH (1.004) < VOH (1.8)`, as required in section 5. The switching threshold lies between VIL and VIH, as it must.
- **Large margins:** `NML = 0.74 V` and `NMH = 0.80 V` are about 41 % and 44 % of VDD. The ideal maximum is `VDD/2 = 0.9 V`. So the real inverter reaches roughly 80 to 90 % of the ideal margin.
- **Narrow undefined region:** `VIH − VIL = 0.26 V`, only about 14 % of VDD. The transition is steep, which means a high gain around Vm, and a very small fraction of the input range is undefined.
- **Slightly asymmetric:** `NMH` is a little larger than `NML`. With the middle of the transition at about `(0.744 + 1.004)/2 = 0.874 V`, slightly below `VDD/2 = 0.9 V`, the transition sits a little to the left, so the margin on the high side is a bit larger. A slightly wider PMOS would centre it.
- **Numerical note:** the gain comes from numerically differentiating a sweep with a 0.01 V step, so `VIL` and `VIH` are accurate to about that resolution.

---

## 9. Day 4 takeaways

1. Noise margin is the amount of noise (crosstalk, glitches) a logic level can tolerate before it is misread.
2. An ideal inverter switches abruptly at VDD/2. A real inverter has a finite slope and a gradual transition.
3. `VIL` and `VIH` are the points on the VTC where the slope is −1. Between them lies the undefined region.
4. At slope −1 the gain magnitude crosses 1: outside the region noise is attenuated, inside it is amplified.
5. The ordering `VOL < VIL < Vm < VIH < VOH` must hold for gates to work together.
6. `NML = VIL − VOL` and `NMH = VOH − VIH`. A bump smaller than the margin is tolerated, a bump into the undefined region is unsafe, and a bump past the other threshold is read as the opposite logic value.
7. Changing the PMOS width moves the margin between NMH and NML, but the total changes little. The margins stay large over a wide sizing range.
8. SKY130 inverter (Wp = 1 µm, Wn = 0.36 µm): VIL = 0.744 V, VIH = 1.004 V, VOH = 1.8 V, VOL ≈ 0 V, NML = 0.744 V, NMH = 0.796 V.

---

## 10. Equation quick reference

```
Gain (slope of the VTC)       gain = dVout / dVin

VIL, VIH                      points where gain = −1  (VIL below Vm, VIH above Vm)
Ordering                      VOL < VIL < Vm < VIH < VOH

Noise margin low              NML = VIL − VOL
Noise margin high             NMH = VOH − VIH

Ideal (step) inverter         NML = NMH = VDD / 2
CMOS levels                   VOH = VDD,   VOL ≈ 0
```
