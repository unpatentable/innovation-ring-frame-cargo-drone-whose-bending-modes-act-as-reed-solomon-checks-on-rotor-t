# Ring-Frame Cargo Drone Whose Bending Modes Act as Reed-Solomon Checks on Rotor Thrust

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Space & Aerospace](https://unpatentable.org/innovation/?domain=space-aerospace)
**Subdomain:** [Aircraft Design](https://unpatentable.org/innovation/?domain=space-aerospace&subdomain=aircraft-design)

---

### Why We Invented This Technology
Docket: open problem #12313 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
This cargo drone replaces the stiff, centrally loaded airframe with a deliberately floppy carbon ring. Eight identical nodes each lift their own battery and one-eighth of the payload. A closed ring with eight equal nodes has a useful property: its bending harmonics are the parity symbols of a real-number Reed-Solomon code over rotor thrusts. Correct thrust patterns, including manoeuvres, bend nothing, so any bending is an error syndrome that locates the faulty rotor. The frame is therefore sized for thrust errors, not for lift. Calculated estimates close at 24.9 kg empty including batteries, 100 kg payload and 18.5 km. This is a paper design that has not been tested.

## Background & Prior Work
Conventional multirotors carry payload centrally, so arms bend under full lift and are stiffened to keep structural modes away from the controller. Parts of the remedy already exist. [US 9,205,922](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9205922) suspends a load from points beneath each rotor to avoid frame flexing. [US20160214728A1](https://patents.google.com/patent/US20160214728A1/en) removes the central payload and its connecting arms. [US 12,686,507](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12686507) diagnoses rotor degradation from boom strain using trained classification and regression. Parity-space residuals have been applied to [multirotor actuator faults](https://www.researchgate.net/publication/371937661_Actuator_Fault_Detection_Identification_and_Control_of_a_Multirotor_Air_Vehicle_Using_Residual_Generation_and_Parameter_Estimation_Approaches).

This design claims none of those elements alone. Its difference is geometric: the airframe is shaped so that its elastic harmonics form an algebraic error-correcting code. That code both nulls frame load and locates faults without training data.

## Competitive Landscape & Strategic Edge
Heavy-lift multirotors and conventional helicopters typically carry about their own weight or less. DLC-1 showed that 4:1 is achievable, but DLC-2 adds distance, so battery mass competes directly with structure. Developers usually improve motors, cells and laminates separately. The blind spot is the assumption that flexibility is a defect. Here flexibility is the signal: a softer ring gives larger strain per newton of thrust error, which gives earlier and clearer decoding. Reliable decoding lets rotor and frame margins shrink, which permits a softer ring. That loop links structure, controls, propulsion and energy, so one architectural change improves several mass items together.

## Core Concept
**Inversion.** A normal frame transmits lift to a load. This frame transmits only disagreement between rotors. Each of eight nodes on a 2.48 m radius ring carries a rotor, motor, reduction drive, controller, 1.05 kg battery and 12.5 kg payload pod directly below the hub. Loaded node mass is about 15.6 kg and hover thrust T is about 153 N.

**The code.** For node masses mᵢ at (xᵢ, yᵢ), any rigid heave, roll or pitch needs thrusts tᵢ = mᵢ(a + bxᵢ + cyᵢ). These vectors are the codewords, and they cause zero out-of-plane frame bending because each node lifts exactly its own inertial load. A nonzero codeword vanishes only at nodes lying on one line. Minimum distance is therefore n minus the largest number of collinear nodes. *Design rule: no three nodes in a line.* An eight-node ring reaches the maximum distance of 6, whereas a 2×4 grid reaches only 4.

With equal nodes, codewords occupy circular harmonics 0 and ±1. Harmonics 2 to 6 are five consecutive parity symbols, which is exactly a discrete-Fourier-transform Reed-Solomon code. Physically, they are the ring's bending modes. Uniform gusts and linear gust gradients that load all nodes proportionally are also codewords, so they do not trigger false faults.

**Syndrome measurement.** Strain bridges sit at the nodes, not mid-segment, where harmonic 4 bending is zero by symmetry. Each node also has an accelerometer. For harmonics k = 2, 3, 4:

Sₖ = m·fₖ + Kₖ·εₖ − t_cmd,ₖ

Here fₖ is the transform of nodal specific force, εₖ of nodal strain, Kₖ a ground-calibrated stiffness, and t_cmd the commanded thrust passed through a rotor-lag model. The accelerometer term responds first; the strain term dominates in steady state.

**Decoder (200 Hz, averaged over one rotor revolution, about 70 ms):**
1. Transform the eight strains and accelerations, then form S₂, S₃ and S₄. Real signals give S₅ = S₃* and S₆ = S₂*.
2. *Small, dispersed syndrome:* treat it as payload mismatch, wear or turbulence. Integrate its inverse transform into thrust trim until strain approaches zero. Trim then matches actual node masses.
3. *Large syndrome, above 0.25T, with |S₂| ≈ |S₃| ≈ |S₄|:* declare a single-point fault. Its node number p follows from S₃/S₂ = e^(i2πp/8), and its size is |S₂|.
4. *Unequal magnitudes:* test for two faults by solving Sₖ + Λ₁Sₖ₋₁ + Λ₂Sₖ₋₂ = 0 for k = 4, 5, 6. The roots locate both nodes.
5. Compare with motor telemetry, reallocate thrust and land.

**Correction.** Spin directions follow + − + − − + − +, so opposite rotors counter-rotate. If one rotor fails, its opposite is unloaded and the other six rise to 1.33T, leaving three rotors of each spin and balanced yaw torque. Hubs are canted 3° tangentially to reinforce yaw, raising the effective yaw arm from about 0.075 to 0.20 m. Static thrust capability is 1.5T per rotor. The code can locate two arbitrary faults, but the rotors can only sustain full-load flight after one fault or an opposite pair.

**Ring sizing.** The failed-rotor case governs, giving 153 N·m at the failed node and its opposite. Applying 1.5 for dynamics and 1.5 for safety gives 344 N·m. A 50 mm carbon/epoxy tube with 0.6 mm wall, mostly axial fibre with ±45° plies, then sees about 300 MPa. Tube mass is about 2.25 kg. Eight lightly tensioned 3 mm carbon spokes restrain in-plane ovalling without adding much out-of-plane stiffness.

Assuming EI ≈ 3,050 N·m² and GJ ≈ 1,110 N·m², loaded modes are estimated at 1.2, 3.5 and 7.0 Hz, below the 14.6 Hz rotor frequency. Codeword commands do not excite them. Rotor inflow damps them, by roughly 8% of critical in the lowest mode. Steady saddle deflection after a failure is about 0.12 m.

**Propulsion.** Each two-blade rotor is 1.85 m in diameter with 93 mm mean chord, a teetering hub, and about 880 rpm in loaded hover. A roughly 0.3 kg brushless motor drives it through a 5:1 reduction, delivering 11.5 N·m in hover.

**Mass budget (estimates).**

| Item | kg |
|---|---|
| Ring, spokes, joints | 3.1 |
| Rotors | 3.2 |
| Motors, reductions, bearings | 4.8 |
| Controllers, aluminium equalising bus, wiring | 1.2 |
| Avionics, sensors | 0.5 |
| Legs, latches, fairings | 1.9 |
| Batteries (330 Wh/kg packaged) | 8.4 |
| Contingency | 1.8 |
| **Empty total** | **24.9** |

**Delivery.** All pods touch down together. Latches open only after strain and thrust readings confirm that the ground carries every pod.

## Physics & Logical Feasibility
Total disk area is 21.5 m². At 125 kg and sea level, ideal hover power is 5.9 kW. A 0.70 figure of merit, 3% download and 86% drive efficiency give about 10.1 kW electrical. At 18 m/s, estimated shaft power is 2.4 kW induced, 1.9 kW profile and 2.1 kW parasite, or about 7.4 kW electrical.

The 14.8 km loaded loop takes 823 s and uses 1.70 kWh. Climb adds 0.04, two hover minutes 0.34 and the 3.7 km return 0.12, totalling 2.2 kWh. The 2.77 kWh battery leaves about 20%.

This depends on three assumptions: payload divisible into near-equal pods, equivalent drag area near 0.6 m² with faired pods and tube, and high-energy cells sustaining 3.6C in hover and about 4.2C after a rotor failure.

## Implementation Readiness & Key Constraints
All parts are existing component classes: carbon tube, brushless motors, strain bridges, inertial sensors and silicon-anode lithium cells. A small team could plausibly follow this 18–24 month plan:

1. **Months 0–4:** test cells at 4.2C, and one propulsion node for thrust and efficiency.
2. **Months 3–8:** build the ring, calibrate Kₖ with known weights, and decode deliberately removed loads.
3. **Months 7–13:** fly a quarter-scale ring with commanded rotor faults.
4. **Months 12–24:** complete full-scale tethered flight, loaded hover, then the full course.

An indicative budget is $300,000 labour, $110,000 hardware, $40,000 testing and approvals, and $40,000 contingency, totalling $490,000. The main dependencies are cell discharge performance, low-drag fairings and reduction-drive life.

## Utility & Purpose
The aircraft addresses the cost penalty that keeps vertical lift a niche: too much machine per kilogram delivered. One sub-25 kg aircraft would carry 100 kg of water, food, medical supplies, seed or tools to a site without a runway or intact road. Most such cargo already arrives in divisible units, which suits eight 12.5 kg pods. Beneficiaries include disaster-response agencies, clinics cut off by flooding, remote farms and mountain communities. The ring can be divided into carryable segments, although splices add mass and need calibration after assembly. Decoded rotor faults could also support maintenance before a failure occurs.

## Potential Applications & Impact
Beyond cargo, the geometry suits agricultural spraying, where eight distributed tanks drain together, and wide-area sensing, where instruments benefit from separation. The code extends to larger rings: with n non-collinear nodes, distance grows as n − 2, so larger aircraft gain stronger fault location.

The wider contribution is a design method. Engineers could choose structural geometry for its coding distance as well as its strength. Similar thinking may help large space reflectors, floating platforms and multi-crane lifting, wherever many actuators support one flexible body. If validated, structural compliance would become a measurable resource, and coding theory would offer airframe designers explicit rules for actuator placement.

## Market/Adoption Feasibility (If Applicable)
Repeated identical nodes simplify production and spares: one motor, drive, blade set and battery type serves the whole vehicle. Prototype hardware is estimated at $30,000–40,000 per aircraft, with batteries and carbon parts dominating. The decoder needs only small matrix operations and runs on ordinary flight-control processors. Barriers include the 6.8 m overall diameter, sorting cargo into matched pods, and limited cycle life of high-energy cells. Early adoption is most realistic with relief organisations and agricultural operators working over sparsely populated land. Open publication lets local manufacturers build and adapt the design without licences, while buyers retain multiple suppliers.

## Risk & Counterarguments
The strongest objection is that motor telemetry already reveals dead motors. It does not directly measure blade damage, thrust loss or frame load, which the ring does. Batteries are the largest risk: at 240 Wh/kg packaged, the same 8.4 kg stores only 2.0 kWh and misses the mission. Rotor-wake interactions could raise cruise power or create persistent false syndromes. Two adjacent failures at full load are not survivable. Temperature and humidity may shift strain readings, requiring zeroing before flight. A single indivisible 100 kg object is outside the primary design. Loaded flight exceeds 55 lb and needs FAA exemption, visual line of sight, a 250 ft ceiling and cleared ground beneath.

## Open Questions & Future Research Directions
Priority questions are how wake interference distributes across harmonics at 18 m/s, how much node-mass mismatch the simple ratio decoder tolerates, and how fatigue changes Kₖ. For unequal pods, a weighted code using measured masses should replace the plain transform. Researchers should compare 7-, 8- and 10-node rings for total mass and decoding margin. An optional higher-risk embodiment would hang one indivisible load from eight equalised lines. It introduces ring compression, swing and extra drag, so it needs separate stability analysis. Another path is using syndromes to schedule blade replacement, supported by openly shared flight datasets.

## Novelty Threshold Justification
**Medium-to-High; formally classified as Medium Novelty**, because it is a cross-domain synthesis using known components. The closest art is [US 9,205,922](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9205922) for under-rotor loads and [US 12,686,507](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12686507) for boom-strain diagnosis. On the coding side, [real-number DFT decoding](https://arxiv.org/pdf/1111.0654) is established. New relative to these are: (1) a ring frame whose bending harmonics are consecutive Reed-Solomon syndromes; (2) the no-three-collinear rule for maximising airframe code distance; (3) fault location by harmonic ratio; and (4) one syndrome both nulling structural load and triggering reallocation. The searches found no combination of these. Only excerpts were reviewed, so this is not a legal novelty opinion.

## References & Prior Art Checks
- Reed and Solomon, "Polynomial Codes over Certain Finite Fields," 1960 (recall).
- Marshall, "Coding of Real-Number Sequences for Error Correction," IEEE JSAC, 1984 (recall).
- Classical circular-ring vibration theory, Love and Timoshenko (recall).

**Prior art searched:**
1. *"flexible frame multirotor strain gauge arm bending feedback rotor fault detection isolation structural modes thrust allocation"*: [US 12,686,507](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12686507); [Rotor FDI with dozens of rotors](https://www.cis.upenn.edu/~linhphan/papers/gandhi-lars24.pdf).
2. *"Reed-Solomon OR "DFT code" OR "real-number code" syndrome decoding actuator fault multirotor octocopter control allocation parity space error correcting code"*: [arXiv 1111.0654](https://arxiv.org/pdf/1111.0654); [multirotor residual generation](https://www.researchgate.net/publication/371937661_Actuator_Fault_Detection_Identification_and_Control_of_a_Multirotor_Air_Vehicle_Using_Residual_Generation_and_Parameter_Estimation_Approaches).
3. *"patent multirotor ring frame payload distributed under each rotor reduce bending moment airframe strain sensor thrust distribution heavy lift drone"*: [US 9,205,922](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9205922); [US20160214728A1](https://patents.google.com/patent/US20160214728A1/en).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/ring-frame-cargo-drone-whose-bending-modes-act-as-reed-solomon-checks-on-rotor-thrust)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-ring-frame-cargo-drone-whose-bending-modes-act-as-reed-solomon-checks-on-rotor-thrust)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-ring-frame-cargo-drone-whose-bending-modes-act-as-reed-solomon-checks-on-rotor-thrust)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Ring-Frame-Cargo-Drone-Whose-Bending-Modes-Act-as-Reed-Solomon-Checks-on-Rotor-Thrust.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Ring-Frame-Cargo-Drone-Whose-Bending-Modes-Act-as-Reed-Solomon-Checks-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Ring-Frame-Cargo-Drone-Whose-Bending-Modes-Act-as-Reed-Solomon-Check.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/6CrbSh0jVYxG3_wVH7-zB_bJ4qEc0Cs5iZ9pfY2dITU)
- [View Implementation Guide on Arweave](https://arweave.net/q6EJoQrFoSKXHlr179qHQHv1nMVlrFU0QbLLH0EiDxA)

**Suggested Citation:**
> Unpatentable.org (2026). *Ring-Frame Cargo Drone Whose Bending Modes Act as Reed-Solomon Checks on Rotor Thrust.* Defensive Publication Series.
> https://unpatentable.org/innovation/ring-frame-cargo-drone-whose-bending-modes-act-as-reed-solomon-checks-on-rotor-thrust

---

```json
{
  "domain": "Space & Aerospace",
  "subdomain": "Aircraft Design",
  "published": "2026-12-25",
  "arweave_main_tx": "6CrbSh0jVYxG3_wVH7-zB_bJ4qEc0Cs5iZ9pfY2dITU",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "q6EJoQrFoSKXHlr179qHQHv1nMVlrFU0QbLLH0EiDxA",
  "value_unlocked": "$2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
