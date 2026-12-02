# Neural Lock Immersion System — Comprehensive System Architecture & Hardware Specification

**Author:** Julian Riley Hunter (Ren)  
**Document Version:** 1.0.0  
**Project Inception Timestamp:** December 1, 2026, 7:29 PM EST  
**Status:** Foundational Design Specification & Engineering Reference  
**Target Simulation Host:** Unreal Engine (C++ / Low-Latency Hardware Bridge)  

---

## 1. Executive Summary & Core Philosophy

The **Neural Lock Immersion System** is a closed-loop, non-invasive neural and sensory interface designed to bypass conventional external display and controller bottlenecks and synthesize a cohesive simulation of physical reality. Rather than relying solely on traditional VR head-mounted displays and handheld inputs, the architecture pairs real-time cortical intent decoding and localized motor gating with direct cortical somatosensory feedback, vestibular synchronization, and selective thalamic gating inside a **sub-10 ms closed loop**.

### Core Design Principles
1. **Non-Invasive Cortical Access:** All neural readout and modulation operate strictly non-invasively from outside the skull and upper cervical region—no surgical implants, cranial drilling, or deep brainstem cardiorespiratory interference.
2. **Closed-Loop Sensory Alignment:** Visual, auditory, somatosensory, and vestibular streams are phase-locked within a **< 10 ms** end-to-end budget so the brain perceives virtual actions as physically coherent.
3. **Fail-Safe by Default ("Anti-Lock-In" Guarantee):** Unlike fictional full-dive systems that trap the user, Neural Lock is engineered around a hardware-enforced **normally-open safety architecture**. Any power loss, signal dropout, vital-sign anomaly, or manual abort instantaneously drops all gating and modulation to zero and restores unattenuated real-world awareness.

---

## 2. Neuro-Anatomical Targets & Frequency Architecture

To achieve rich closed-loop immersion without penetrating the cranium or perturbing vital brainstem centers (medulla and pons), the system targets superficial cortical territories (**~1.5–2.5 cm** beneath the scalp) and carefully bounded subcortical/cervical relay pathways using frequency-specific signal processing.

| Biological Target | Anatomical Location | System Role | Target Oscillatory Bands / Pathways | Safety & Precision Controls |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Motor Cortex (M1) & Supplementary Motor Area (SMA)** | Precentral gyrus & medial frontal cortex | **Intent Readout & Motor Lock Trigger:** Captures movement planning and execution signals prior to peripheral muscle contraction to drive virtual kinematics while gating physical limb motion. | **Mu (8–12 Hz)** & **Beta (13–30 Hz)** event-related desynchronization (ERD); **Gamma (30–100+ Hz)** execution bursts. | Somatotopic channel weighting (hand, arm, torso, leg); cranial eye/gaze cues preserved for natural camera orientation. |
| **Primary Somatosensory Cortex (S1)** | Postcentral gyrus (Areas 3b, 1, 2) | **Direct Cortical Haptics:** Delivers temporally patterned neuromodulation simulating tactile contact, surface texture, and proprioceptive limb resistance. | **Beta (13–30 Hz)** & **Gamma (30–80 Hz)** patterned pulse trains mimicking SA1/SA2 and RA1/RA2 mechanoreceptor firing rates. | Strictly bounded amplitude, pulse width, and duty cycle; prevents paresthesia buzz and thermal buildup. |
| **Posterior Parietal Cortex (PPC) & Parieto-Insular Vestibular Cortex (PIVC)** | Parietal lobe & posterior insula / parietal operculum | **Balance & Spatial Motion Sync:** Aligns perceived angular and linear acceleration with virtual camera motion to eliminate sensory conflict and cybersickness. | **Alpha (8–12 Hz)** spatial frame shifts; **Theta (4–8 Hz)** & **Gamma** navigation coupling; vestibular nerve/canal phase sync. | Vestibulo-ocular reflex (VOR) compensation applied to Light Field optics to prevent visual smear. |
| **Visual (V1/V2) & Auditory Cortices** | Occipital & superior temporal lobes | **Attention & Sensory Engagement Monitoring:** Tracks visual focus and auditory attention state to optimize rendering and sensory coherence. | **Occipital Alpha (8–12 Hz)** suppression during active focus; stimulus-locked **Gamma** tracking. | Passive readout only; optical and acoustic transducers shielded from magnetic sensor array. |
| **Thalamus (Selective Relay Nuclei)** | Deep diencephalon (~4–6 cm depth; VPL/VPM, MGN/LGN) | **Selective Sensory Gating:** Attenuates irrelevant real-world background stimuli (e.g., chair pressure, ambient room noise) to deepen virtual isolation. | Millimeter-focal **Transcranial Focused Ultrasound (tFUS)** modulation of specific sensory relay nuclei. | Acoustic skull aberration calibration; strict thermal/mechanical index caps; vital emergency sounds pass through. |

---

## 3. Hardware Subsystems & Machine Specifications

The Neural Lock hardware stack is divided into three modular subsystems connected over a deterministic low-latency data bus.

### 3.1 Subsystem A: Neural & Visual Headset
* **Neural Readout Array:**
  * **Sensor Type:** High-density **Optically Pumped Magnetometer (OPM-MEG)** array paired with dry/semi-dry electrophysiological reference contacts.
  * **Advantage over Legacy SQUIDs:** Operates without cryogenic liquid helium cooling, enabling closer scalp proximity (~4–6 mm standoff), higher signal-to-noise ratio, and a wearable form factor.
  * **Sampling & Spatial Filtering:** Multi-kilohertz synchronous sampling with real-time spatial beamforming and adaptive artifact rejection (filtering ocular blink, cardiac ECG, and facial/jaw EMG artifacts in < 2 ms).
* **Visual & Audio Output:**
  * **Display Architecture:** Low-persistence **Light Field optical engine** providing natural focal-depth cues and eliminating vergence-accommodation conflict.
  * **Audio Architecture:** Open-ear / directional spatial acoustic array decoupled from magnetic sensor zones.
* **Wearability & Ergonomics:**
  * Conformal ventilated lattice inner liner with micro-spring sensor mounts for automatic scalp contact without excessive pressure.
  * Balanced crown-and-occipital counterweight distribution to eliminate facial/nasal fatigue during extended sessions.
  * Active thermal isolation and passive airflow channels separating OPM cell heaters from the user's scalp.

### 3.2 Subsystem B: Cervical Interface ("The Neck Piece")
* **Neuromodulation & Gating Array:**
  * **Deep Targeting:** Multi-element **Transcranial Focused Ultrasound (tFUS)** phased array with cranial/cervical acoustic registration for selective thalamic sensory gating.
  * **Motor & Vestibular Modulation:** Localized low-profile magnetic coils and vestibular nerve interface transducers for descending motor pathway attenuation (**Motor Lock**) and angular/linear balance synchronization (**Vestibular Sync**).
* **Wearability & Thermal Design:**
  * Articulated, breathable collar frame with skin-contact thermistors and acoustic coupling gel/elastomer pads.
  * Automatic power throttling if skin-interface temperature rises above safe comfort thresholds.

### 3.3 Subsystem C: Supplementary Haptic Suit
* **Actuation Layers:**
  * **Micro-Fluidic Pressure Bladders:** Distributed across hands, forearms, shoulders, and torso to provide sustained normal force, grasp resistance, and simulated object weight.
  * **Peltier Thermoelectric Elements:** Closed-loop bidirectional thermal pads rendering localized ambient temperature shifts (cold metal, warm sunlight, wind chill).
* **Role in Hybrid Haptics:**
  * Cortical S1 stimulation handles **instantaneous (< 10 ms) contact onset, sharp impact transients, and fine surface texture**, while the suit reinforces **sustained weight, macro-pressure, and thermal immersion**.

---

## 4. Closed-Loop Signal Pipeline & Sub-10 ms Latency Budget

To maintain seamless perceptual agency inside **Unreal Engine**, the complete sensor-to-actuator pipeline operates within a hard **10.0 ms** frame budget:

| Pipeline Stage | Time Window | Duration | Operations Performed |
| :--- | :--- | :--- | :--- |
| **1. Acquisition & Denoising** | `0.0 – 2.0 ms` | `2.0 ms` | High-rate OPM/biopotential readout; real-time beamforming; adaptive EOG (blink), ECG, and EMG artifact cancellation. |
| **2. Intent & State Decoding** | `2.0 – 4.0 ms` | `2.0 ms` | Band-power extraction (Mu/Beta ERD, Alpha, Gamma); motor vector classification; confidence scoring; **Motor Lock** & **Thalamic Gate** trigger dispatch. |
| **3. Unreal Physics & Haptics** | `4.0 – 7.5 ms` | `3.5 ms` | `FNeuralFrame` ingestion into Unreal C++ subsystem; virtual limb kinematics & collision resolution; `FHapticFeedbackPacket` synthesis. |
| **4. Render & Stimulation Out** | `7.5 – 10.0 ms` | `2.5 ms` | Light Field frame scanout (with VOR compensation), spatial audio mix, S1 patterned pulse train dispatch, and vestibular/suit command output. |

---

## 5. Pre-Start Diagnostics, Vitals Gate & Anti-Lock-In Safety Architecture

Inspired by full-dive interface concepts while enforcing strict real-world human safety, Neural Lock cannot enter active immersion until passing a multi-stage **Power-On Self-Test (POST) and Biometric Readiness Gate**, and it remains guarded at runtime by independent hardware fail-safes.

### 5.1 Pre-Start System & Vitals Sequence (POST)
1. **Stage 1 — Hardware & Watchdog Integrity:** Verifies power rail stability, thermal sensor baselines, tFUS/coil impedance bounds, and independent hardware watchdog heartbeat responsiveness.
2. **Stage 2 — Sensor Lock & Link Verification:** Confirms OPM sensor lock across M1/S1/parietal channels, measures baseline environmental magnetic noise, and verifies deterministic **< 10 ms** round-trip link timing with the Unreal Engine host.
3. **Stage 3 — User Baseline Vitals & Readiness Gate:**
   * Reads resting heart rate, heart-rate variability (HRV), respiratory rhythm steadiness, and skin temperature.
   * Requires explicit user readiness confirmation and baseline biometric stability before arming modulation channels.
   * If vitals indicate acute distress, fever, severe fatigue, or sensor instability, the system **blocks arming** and displays actionable diagnostic feedback.
4. **Stage 4 — Zero-State Confirmation:** Verifies all motor gating, thalamic gating, and cortical stimulation outputs start at **0% duty cycle** prior to session launch.

### 5.2 Runtime Fail-Safes & Failure Recovery Mechanisms
* **Independent Hardware Watchdog (1–5 ms Heartbeat):** A dedicated safety microcontroller monitors the main DSP and Unreal host. Any missed heartbeat immediately severs power to all modulation and gating drivers without waiting for software recovery.
* **Normally-Open / Zero-Power Safe Default:** All sensory gating and motor lock circuits are hardware-biased to **open/inactive** when unpowered—power loss or cable disconnect instantaneously restores normal physical mobility and unattenuated hearing/touch.
* **Hard Analog Amplitude & Thermal Clamps:** Hardware-level limiters cap maximum magnetic, acoustic (tFUS), electrical, and thermal output so software bugs or corrupted packets can never generate harmful energy levels.
* **Dual Emergency Abort Mechanisms:**
  * **Hardware Panic Switch / Squeeze Sensor:** Wired directly to the power-cutoff relay to terminate immersion immediately.
  * **Mechanical Quick-Release:** Low-force breakaway headset and collar latches allowing effortless physical removal at any time.
* **Controlled Disorientation-Safe Ramp-Down:** On non-critical link degradation or biometric stress alerts, visual overlays clear immediately while vestibular and sensory cues ramp smoothly to zero over **100–250 ms** to prevent sudden vertigo.

---

## 6. Software & Simulation Integration Overview (Unreal Engine)

* **Transport Layer:** Lock-free shared memory / local UDP bridge streaming binary `FNeuralFrame` telemetry from the headset DSP into a dedicated Unreal Engine C++ `UGameInstanceSubsystem`.
* **Graceful Fallback Mode:** If neural signal confidence drops below threshold due to sudden head motion or external interference, Unreal automatically blends to standard controller/head-tracking fallback without interrupting the simulation or locking user controls.

---

## 7. Development Roadmap (Documentation to Prototype)

1. **Phase 1 — Architectural & Safety Specifications (Current):** Complete GitHub documentation suite (`README.md`, `LICENSE`, `docs/architecture-spec.md`, `docs/safety-and-prestart.md`).
2. **Phase 2 — Pre-Start Diagnostic & Safety UI/Animation:** Build visual startup sequence and interactive telemetry mockups demonstrating the POST, vitals verification, and fail-safe states.
3. **Phase 3 — Signal Pipeline & Latency Simulator:** Model band-pass filtering, artifact cancellation, and the 10 ms closed-loop timing budget in software.
4. **Phase 4 — Unreal Engine World & Hardware Bridge:** Implement `FNeuralFrame` / `FHapticFeedbackPacket` C++ structs and test closed-loop interaction inside an Unreal Engine environment.
