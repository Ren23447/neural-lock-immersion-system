# Neural Lock Immersion System — Hardware Design, Mechanical Layout & Power Engineering (`DESIGN.md`)

**Author:** Ren (Julian Riley Hunter)  
**Document Type:** Detailed Hardware Design, Mechanical Layout & Power Architecture Specification  
**Version:** 1.0.0  
**Project Inception Timestamp:** December 1, 2026, 7:29 PM EST  
**Status:** Active Hardware & Mechanical Engineering Blueprint (Suit-Free Architecture)

---

## 1. Design Philosophy & System Overview

The **Neural Lock Immersion System** is a non-invasive, closed-loop neural and sensory interface engineered around a **two-part wearable hardware assembly**:
1. **Subsystem A — Neural & Visual Headset:** A counterbalanced cranial crown housing a sectioned **Optically Pumped Magnetometer (OPM-MEG)** sensor lattice, active magnetic field-nulling coils, a low-persistence **Light Field Optical (LFI) visor**, gaze tracking, and magnetically decoupled **3D spatial & bone-conduction audio**.
2. **Subsystem B — Articulated Cervical Interface ("The Neck Piece"):** A multi-axis articulated collar suspended from the rear occipital hub, housing sectioned neuromodulation and gating hardware (**Motor/Vocal Lock**, **Vestibular Sync**, and **Thalamic `tFUS` Gating**) alongside an active skin-contact **Cooling Mantle**.

### Key Architectural Decisions Reflected in This Layout
* **External Haptic Suit Deprecated:** All physical suit actuators (micro-fluidic bladders and Peltier pads) are excluded. Because descending physical motor execution is gated at the cervical level and real-world sensory inflow is attenuated at the thalamus, external suit haptics are counter-intuitive and redundant. Tactile contact, texture, object weight, grip resistance, thermal shifts, and impact transients are rendered directly via **Primary Somatosensory Cortex (S1)** neuromodulation paired with **vestibular**, **optical**, and **bone-conduction audio** cues.
* **Functional Chip Sectioning by Signal Role:** Hardware modules are partitioned strictly by what biological signals they **read** (Cranial Lattice Sections `A1–A4`) or **intercept/modulate** (Cervical Collar Sections `B1–B3`), preventing cross-talk and simplifying per-channel calibration.
* **Standard Household Power Compatibility:** Designed to run safely from a standard **120V AC (15A) North American household wall outlet** via an isolated, medical/instrumentation-grade external AC-to-DC base station and deterministic low-voltage tethered umbilical, keeping heavy power conversion, thermal exhaust, and fault-cutoff relays off the user's head and neck.

---

## 2. Physical & Mechanical System Layout

### 2.1 Overall Structural Topology & Weight Distribution
To avoid forward neck torque from the Light Field optical visor, the wearable assembly uses a **three-point counterbalanced geometry**:
* **Anterior Zone (Front Visor):** Houses the Light Field optical engine, waveguide stack, aperture array, gaze-tracking cameras/emitters, and light-sealed facial interface cushion.
* **Superior/Parietal Crown (Cranial Lattice Shell):** A rigid-yet-breathable composite exoskeleton supporting the `>500`-channel OPM pod grid, ventilated airflow channels, and segmented flex-PCB routing.
* **Posterior Occipital Hub & Articulated Linkage:** Concentrates the master clock/packetizer hub, optical/acoustic driver electronics, and rear counterweight mass behind the occiput, suspending the **Cervical Interface Collar** via a dual-pivot articulated arm.

```text
                  [ Cranial OPM Lattice Shell ]
             (A1: M1/Speech | A2: S1 | A3: PPC/V1-V2)
                        /                     [ LFI Optical Visor ]                 [ Occipital Sync & Power Hub ]
    (Waveguides + Gaze)                           |
           |                              (Dual-Pivot Articulated Arm)
    [ Temporal Audio ]                            |
    (Acoustic Guides +                    [ Cervical Interface Collar ]
     Bone-Conduction)                     (B1: Motor/Vocal Lock | B2: Vestibular
                                           B3: tFUS Array + Cooling Mantle)
                                                  |
                                      [ Low-Voltage Tethered Umbilical ]
                                                  |
                                      [ Desk Base Station -> 120V Wall Outlet ]
```

### 2.2 Subsystem A — Cranial OPM Lattice & Pod Mechanical Stack

#### A. Hair-Tolerant Sensor Pod Stack (Scalp-to-Shell Cross-Section)
Magnetic fields pass through hair without attenuation, but uneven standoff distance or pod rocking during head movement creates magnetic motion artifacts. Every OPM pod uses a repeatable five-layer mechanical stack:
1. **Scalp-Contact Compliant Tip (Layer 1):** Smooth, low-friction biocompatible elastomer tip with rounded parting geometry that slides gently through straight or layered hair without snagging or pinching.
2. **Micro-Spring Suspension Guide (Layer 2):** Non-magnetic beryllium-copper or polymer micro-spring barrel providing ~4–6 mm of compliant travel so every pod seats evenly against the scalp contour regardless of hair thickness.
3. **Thermal Isolation Barrier & Air Gap (Layer 3):** Aerogel/polyimide thermal break + passive radial vent channels preventing internal alkali vapor-cell heaters from warming the scalp.
4. **OPM Physics Package & Local Nulling Coil (Layer 4):** Miniaturized alkali vapor cell (e.g., rubidium), VCSEL pump/probe laser, photodiode detector, and tri-axial micro-nulling coil wrapped around the pod housing.
5. **Segmented Flex-PCB Interposer (Layer 5):** Multi-layer polyimide flex circuit carrying differential clock, power, and multiplexed serial data to the occipital hub while minimizing current loop area.

#### B. Sectioned Cranial Chip Layout (`Sections A1–A4`)
Rather than a single undifferentiated sensor mesh, the crown PCB is divided into four electrically and logically isolated zones:

| Section ID | Anatomical Coverage | Signals Read / Handled | Hardware & Chip Stack |
| :--- | :--- | :--- | :--- |
| **Section A1** | Precentral Gyrus (`M1`), Supplementary Motor Area (`SMA`) & Ventral Speech Motor Zones | Voluntary limb motor planning/execution bursts (`Mu 8–12 Hz`, `Beta 13–30 Hz` ERD, `Gamma 30–100+ Hz`) and speech/articulation motor intent prior to muscle or vocal-fold activation. | High-priority low-latency OPM pod bank + dedicated TIA/lock-in ADC front-end + fast intent-trigger line directly linked to Collar Section `B1`. |
| **Section A2** | Postcentral Gyrus (`S1`, Areas 3b, 1, 2) | Somatotopic tactile, pressure, proprioceptive, and thermal cortical state + direct S1 neuromodulation feedback verification. | Isolated OPM readout pods paired with temporally patterned S1 stimulation drivers (strictly amplitude/pulse-width clamped). |
| **Section A3** | Posterior Parietal Cortex (`PPC`), Parieto-Insular Vestibular Cortex (`PIVC`) & Occipital (`V1/V2`) | Spatial orientation framing (`Alpha 8–12 Hz`, `Theta 4–8 Hz`), motion context, and passive visual/auditory attention engagement (`Occipital Alpha` suppression). | Orientation/attention OPM readout pods synchronized with Light Field VOR stabilization and 3D spatial audio head-tracking. |
| **Section A4** | Distributed Reference & Crown Perimeter | Ambient geomagnetic drift, neighbor pod cross-talk, ocular blink (`EOG`), cardiac (`ECG`), and facial/jaw/neck (`EMG`) artifacts. | Reference magnetometers, master PLL clock generator, tri-axial active field-nulling coil drivers, and real-time adaptive artifact canceller (`< 2.0 ms`). |

### 2.3 LFI Optical Visor & Magnetically Decoupled Audio Layout

#### A. Light Field Optical (LFI) Visor Stack
* **Optical Path Order (Back-to-Eye):** High-refresh micro-display panel -> Micro-lens / Light Field aperture array -> Multi-plane waveguide stack -> Eye-relief spacer + dual infrared gaze-tracking cameras.
* **Functional Role:** Projects directional light rays so the eye focuses naturally across near and far virtual depths (eliminating vergence-accommodation conflict), while real-time gaze + `Section A3` telemetry drives **vestibulo-ocular reflex (VOR) compensation** during frame scanout (`7.5 – 10.0 ms`).
* **EMI / Magnetic Shielding:** Display drivers and gaze LEDs sit forward of a mu-metal / conductive shielding bulkhead so switching currents do not leak into the `A1–A3` OPM lattice.

#### B. Magnetically Decoupled 3D Spatial & Sub-Bass Audio Layout
Standard dynamic speakers use strong permanent magnets that saturate or distort nearby OPM sensors. Neural Lock splits audio across two magnetically clean paths:
* **Directional Spatial Path (Mid/High Frequencies & HRTF Cues):** Piezoelectric or electrostatic transducers mounted in the shielded occipital/temporal housing pipe sound forward through contoured **open-ear acoustic waveguides** aimed at the pinna—preserving natural outer-ear cues without heavy ear cups or stray magnetic fields.
* **Physical Sub-Bass Path (Low-Frequency Weight & Impact):** Magnetically shielded **bone-conduction transducers** seated against the mastoid/temporal bone deliver low-frequency acoustic vibration (explosions, footsteps, heavy machinery, close impacts) synchronized with S1 cortical haptics.

### 2.4 Subsystem B — Articulated Linkage & Cervical Interface Collar

#### A. Dual-Pivot Articulated Neck Arm
* **Kinematics:** Connects the occipital hub to the collar via upper and lower rotary/ball-joint pivots with controlled friction damping, allowing full head **yaw (left/right)**, **pitch (up/down)**, and **roll (tilt)** without pulling the cranial pods off scalp alignment.
* **Internal Service Loop:** Carries shielded differential data lines, isolated low-voltage power rails, and coolant/thermal sense lines inside a flexible service loop with strain-relief boots at every pivot.

#### B. Sectioned Cervical Collar Layout (`Sections B1–B3`)
The collar wraps comfortably around the upper cervical and sub-occipital region and is divided into three isolated driver sections:
* **Section B1 — Motor & Vocal Interception Array ("The Motor Lock"):**
  * **Layout:** Positioned along the upper cervical/brainstem-entry corridor.
  * **Function:** Receives verified intent triggers from Cranial `Section A1` and emits localized, hardware-clamped counter-signals to suppress descending limb motor commands and active vocal-fold/orofacial phonation drive—allowing full digital movement and virtual voice while keeping the physical body stationary and silent (leaving resting breathing untouched).
* **Section B2 — Vestibular Synchronization Array:**
  * **Layout:** Seated behind the mastoid/vestibular nerve region on both sides of the upper collar/arm interface.
  * **Function:** Delivers phase-locked vestibular stimulation aligned with virtual camera turns and acceleration so balance cues match visual motion and prevent cybersickness.
* **Section B3 — Selective Thalamic & Sensory Gating Array (`tFUS`):**
  * **Layout:** Multi-element phased **Transcranial Focused Ultrasound (`tFUS`)** transducer array (~2 mm focal spot) coupled via replaceable acoustic elastomer pads and surrounded by a skin-contact **Cooling Mantle** with redundant thermistors.
  * **Function:** Modulates targeted thalamic sensory relay nuclei (`VPL/VPM` somatic, `MGN` auditory, `LGN` visual) to dampen real-world chair pressure and background room noise while allowing emergency alerts/aborts through.

---

## 3. Household Power Engineering & Electrical Budget

### 3.1 Power Architecture: External Base Station vs. Wearable Headset/Collar
Rather than putting bulky AC-DC power supplies, high-wattage voltage regulators, or heavy batteries on your head—which would add weight, heat, and magnetic interference—Neural Lock splits power into two stages:
1. **Desk Base Station (Plugs into Standard 120V AC Household Outlet):**
   * Houses a medical-grade isolated AC-DC power supply (e.g., IEC 60601-1 class isolation), primary DSP/host bridge interface, liquid/air heat exchanger (if active collar cooling is enabled), and the **hardware watchdog power-cutoff relay**.
2. **Low-Voltage Tethered Umbilical (`24V / 12V DC` Bus to Wearable):**
   * Delivers clean, filtered DC power up to the occipital hub and collar, where ultra-low-noise linear/filtered point-of-load regulators step voltage down for the OPM physics packages, LFI optics, and cervical drivers.
   * **Normally-Open Safety Guarantee:** When unpowered or disconnected at the breakaway umbilical, all gating (`B1`, `B3`) and stimulation circuits default to **open/zero output**, immediately restoring full real-world mobility, speech, and sensation.

### 3.2 Subsystem-by-Subsystem Power Consumption Breakdown

| Subsystem / Module | Operating Mode & Engineering Notes | Idle / Standby (POST Ready) | Typical Active Immersion | Peak Transient Load |
| :--- | :--- | :--- | :--- | :--- |
| **Cranial OPM Lattice (`>500` Pods, `A1–A4`)** | Micro-fabricated alkali vapor-cell heaters (thermally isolated), VCSEL lasers, TIAs, lock-in ADCs, and local tri-axial nulling coils (~60–90 mW per pod active). | `28 W` (thermal warm-up hold) | `42 W` | `55 W` |
| **LFI Optical Visor & Gaze Tracking** | Dual low-persistence micro-displays, waveguide illumination, and IR eye-tracking cameras/emitters. | `6 W` | `14 W` | `18 W` |
| **3D Spatial & Bone-Conduction Audio** | Piezoelectric/electrostatic waveguide drivers + shielded mastoid bone-conduction sub-bass transducers. | `1 W` | `4 W` | `8 W` |
| **Cervical Collar (`B1` Lock, `B2` Vestibular, `B3` `tFUS`)** | Phased `tFUS` array (pulsed low duty cycle), vestibular drivers, and cervical motor/vocal gating coils. | `2 W` | `18 W` | `32 W` |
| **Cooling Mantle & Micro-Blower / Peltier Loop** | Active thermal extraction keeping scalp and cervical elastomer pads at comfortable skin temperature. | `5 W` | `22 W` | `35 W` |
| **Occipital Sync Hub & Base Station DSP / Watchdog** | High-speed FPGA/DSP packetizer, master clock PLL, safety watchdog MCU, and PSU conversion overhead (~88% PSU efficiency). | `13 W` | `25 W` | `32 W` |
| **TOTAL SYSTEM WALL DRAW (120V AC)** | **Complete Neural Lock Hardware Stack (Excluding Gaming PC/Console)** | **`~55 W`** | **`~125 W`** | **`~180 W`** |

> **Note on Total Room Power:** If you run the simulation host (e.g., an Unreal Engine desktop PC with a dedicated GPU) on the same room circuit, add ~`250–450 W` for the PC during gameplay, bringing combined **Neural Lock + PC** wall draw to roughly **`375–575 W`**.

### 3.3 What This Means on a Standard Household Circuit & Electric Bill
* **Household Outlet & Breaker Load:**
  * A standard North American bedroom/living-room circuit is **120V AC at 15 Amps (`1,800 W` max capacity, `1,440 W` continuous safe limit)**.
  * At **`125 W` typical (`~1.04 A`)** and **`180 W` peak (`~1.50 A`)**, the Neural Lock hardware uses **less than 10% of a single standard household outlet's capacity**—roughly the same power as a bright desk lamp + laptop charger, and far less than a gaming PC, space heater (`1,500 W`), or hair dryer.
  * Even combined with a gaming PC (`~400–550 W` total), it runs comfortably on a normal household wall outlet without tripping breakers or needing special 240V wiring.
* **Estimated Household Electricity Cost (at `$0.15 / kWh` US average):**
  * **Per 2-Hour Immersion Session (`125 W` avg = `0.25 kWh`):** **`~$0.04` (4 cents)** for the Neural Lock system alone.
  * **Per Month (2 hours/day, 30 days = `7.5 kWh`):** **`~$1.13 / month`**.
  * **24/7 Warm-Standby + 2 hrs/day Active (`~43 kWh / month`):** **`~$6.45 / month`**.

---

## 4. Safety, Thermal & Fail-Safe Hardware Interlocks

1. **Hardware Watchdog Cutoff (`1–5 ms` Heartbeat):** Independent safety MCU monitors the occipital hub and base station DSP; any missed heartbeat opens the physical power relay to `B1`, `B2`, `B3`, and `S1` drivers within milliseconds.
2. **Normally-Open / Zero-Power Safe Default:** Unpowered gating and stimulation lines physically default to open/zero—unplugging the umbilical, hitting the **Hardware Panic Squeeze Switch**, or losing household wall power instantaneously releases Motor/Vocal Lock and restores normal mobility, speech, and sensation.
3. **Closed-Loop Thermal Clamps:** Dual redundant thermistors at both the cranial liner and cervical Cooling Mantle enforce hard analog power throttling if skin-facing temperature rises above safe comfort thresholds (`> 38.5°C` skin contact limit).
4. **Mechanical Quick-Release Latches:** Low-force breakaway latches on the crown strap, LFI visor, and cervical collar allow effortless physical removal in under 2 seconds at any time.

---

## 5. Bench-to-Prototype Hardware Build Sequence

1. **Step 1 — Desk Base Station & Safety Relay Board:** Build the isolated `24V/12V` power distribution unit, hardware watchdog MCU, panic cutoff relay, and thermistor thermal-clamp controller first so every subsequent test is hardware-protected.
2. **Step 2 — Single OPM Pod & Hair-Standoff Fixture:** Assemble one complete 5-layer OPM sensor pod (elastomer tip, micro-spring guide, thermal barrier, vapor cell + nulling coil, TIA/ADC readout) and verify clean magnetic signal capture and thermal isolation.
3. **Step 3 — Sectioned Crown Strip (`A1–A4`) & Flex-PCB Hub:** Populate a multi-pod test arc over `M1/Speech`, `S1`, and `PPC/V1-V2` zones with master clock sync and real-time EOG/EMG artifact cancellation.
4. **Step 4 — LFI Optical Visor & Magnetically Decoupled Audio Rig:** Integrate the waveguide Light Field visor with gaze tracking and verify zero magnetic interference from the piezoelectric waveguide and bone-conduction audio drivers.
5. **Step 5 — Articulated Linkage & Sectioned Cervical Collar (`B1–B3`):** Connect the dual-pivot neck arm and test `B1` motor/vocal gating, `B2` vestibular sync, and `B3` `tFUS` + Cooling Mantle under full POST and fail-safe verification.
