# Axial fan for computer cooling

**Advanced Fluid Dynamic Design · Team 01 · Release 2 · 22 December 2026**

We designed a nine-blade rotor for a 120 mm fan using the Noctua NF-A12x25 PWM as the reference. The target is **45.6 m³/h at 14.906 Pa static pressure rise and 2,000 rpm**. The design files define a complete rotor. The simulations cover one radial section, and the proposed test bench has yet to be built.

## Revision history

| Revision | Scope | Document |
|---|---|---|
| Release 2 | Rotor geometry and CAD, section CFD, test bench and uncertainty analysis | Current document |
| Release 1 | Preliminary geometry, mean-line analysis, simulation plan and measurement concept | [Release1 · 5723827](https://github.com/UPC-Fluid-Mechanics/2026-Team01/tree/Release1) |
| Release 0 | Project definition and initial specifications | [Release0 · d390e50](https://github.com/UPC-Fluid-Mechanics/2026-Team01/tree/Release0) |

[Published releases](https://github.com/UPC-Fluid-Mechanics/2026-Team01/releases) · [Document history](https://github.com/UPC-Fluid-Mechanics/2026-Team01/commits/main/PROJECT.md)

## Contents

[1. Team](#1-team-organization) · [2. Reference fan](#2-reference-fan) · [3. Specifications](#3-technical-specifications) · [4. Applications](#4-applications) · [5. Design](#5-rotor-design) · [6. CFD](#6-computational-fluid-dynamics) · [7. Experimental](#7-experimental-study) · [8. Conclusions](#8-conclusions-and-open-work) · [9. AI disclosure](#9-use-of-artificial-intelligence)

| Workstream | Main evidence | What it establishes |
|---|---|---|
| Design | [D1](1.%20Design/D1_fundamentals_and_dimensional_analysis.ipynb) · [D2](1.%20Design/D2_mean_line_analysis_and_2d_cascade.ipynb) · [D3](1.%20Design/D3_radial_equilibrium_equation.ipynb) · [D4](1.%20Design/D4_blade_and_rotor_design.ipynb) | Operating point, loading distribution and section geometry |
| CFD | [Isolated profile](2.%20CFD/Profile%20Simulation.md) · [Periodic cascade](2.%20CFD/Data/Cascade/README.md) | Section forces, pressure and sensitivity to mesh refinement |
| Experimental | [Experimental notebook](3.%20Experimental/Experimental.ipynb) | Instrument requirements, bench dimensions and operating procedure |

## 1. Team organization

To ensure efficient and effective work, the project has been structured into three distinct categories to be covered by group members, in accordance with the project guidelines. Certain rules and regulations have also been established to help maintain an equitable and professional work pace.

### 1.1. Role Assignments
- **Martí Buil (Team Leader & Design Expert):** Responsible for group coordination, delivery deadlines, and project quality. As a Design Expert, Martí will also be responsible for CAD modeling and the physical design of the axial fan.
- **Pol Sabaté (Test & Experimentation Expert):** Responsible for the experimental phase of the project, in charge of measuring the axial fan's actual performance and collecting data to help validate CFD simulations and theoretical calculations.
- **Pau Pujol (CFD Expert):** Responsible for Computational Fluid Dynamics (CFD) analysis. Pau’s role involves airflow simulation, pressure distribution analysis, and aerodynamic efficiency evaluations of the axial fan.

### 1.2. Group Regulations
To maintain a productive work environment and effective collaboration, the following set of regulations and guidelines has been established; all group members must adhere to them throughout the project.

1. **Communication & Meetings:** The team must maintain active communication channels at all times, ensuring the ability to exchange information continuously and assist other group members with any questions.
2. **File Management & Version Control:** All newly created files must be shared and validated by all three group members. Established folder structures must be respected, and appropriate file naming conventions used to ensure clarity.
3. **Internal Deadlines:** To ensure the quality of deliverables, work must be completed 24 hours prior to the official deadline. This ensures not only timely submission but also allows for additional time to discuss the technical aspects of the work performed.
4. **Decision Making & Conflict Resolution:** Decisions regarding technical and design concepts must be subject to group review. In the event of a disagreement on a specific issue, proposals will be put to a group vote. If no resolution is reached, the Group Leader will make the final decision to ensure progress continues.
5. **Workload Equity:** All group members must contribute equitably and offer assistance if a designated expert lacks sufficient time. The goal is not merely to complete individual tasks, but to finish the project and deliver work that meets expectations.

## 2. Reference fan

The NF-A12x25 PWM provides a commercial pressure–flow curve, frame envelope and speed reference. The project rotor uses newly calculated blade sections. Commercial ratings describe the reference product. The redesigned rotor still requires performance tests.

## 3. Technical specifications

### 3.1 Dimensions and drive

| Parameter | Value | Basis |
|---|---:|---|
| Frame without pads | 120 × 120 × 25 mm | Commercial envelope |
| Frame with pads | 120 × 120 × 27 mm | Commercial envelope |
| Mounting hole pitch | 105 × 105 mm | Frame interface |
| Rotor / hub diameter | 108 / 52 mm | Release 2 design |
| Radial blade span | 28 mm | (108 − 52) / 2 |
| Blade count | 9 | Rotor design |
| Drive | 12 V, 4-pin PWM | Commercial reference |
| Electrical input | 1.20 W typical, 1.68 W maximum | Commercial reference |

The 114/50 mm diameters used in Release 1 were provisional. All calculations below use the revised rotor. Confirm the casing bore, mounting opening and running clearance against the physical assembly before manufacture.

### 3.2 Performance and selected operating point

The commercial curve pairs flow with static pressure at 2,000 rpm. The highlighted row sets the design target.

| Flow (m³/h) | Static pressure (mmH₂O) |
|---:|---:|
| 0 | 2.34 |
| 18.7 | 1.92 |
| **45.6** | **1.52** |
| 76.5 | 0.87 |
| 102.1 | 0 |

The rated endpoints are 102.1 m³/h at free delivery and 2.34 mmH₂O at shutoff. At the selected intermediate point the static air power is 0.189 W. A power curve is needed to locate the best efficiency point (BEP). The rated electrical input alone cannot establish efficiency at each flow.

## 4. Applications

| Installation | Main resistance | Design implication |
|---|---|---|
| CPU tower heatsink | Narrow fin passages | Compare available pressure with the fin-stack pressure loss. |
| Liquid cooling radiator | Fins, tubes and bypass gaps | Seal the perimeter and determine the operating point on the system curve. |
| Filtered case intake | Mesh and dust filter | Check how the flow changes as filter resistance increases. |

The planned bare-fan test isolates the rotor and frame from these installation effects.

## 5. Rotor design

### 5.1 Operating point and scaling

[D1](1.%20Design/D1_fundamentals_and_dimensional_analysis.ipynb) defines the reference scales. At 2,000 rpm the angular speed is 209.44 rad/s. With air density 1.20 kg/m³ and dynamic viscosity 1.81 × 10⁻⁵ Pa·s, the corrected dimensions give the following quantities.

| Quantity | Definition | Value |
|---|---|---:|
| Annular area | π (rt² − rh²) | 0.007037 m² |
| Mean axial speed | Q / A | 1.800 m/s |
| RMS radius | √((rt² + rh²) / 2) | 42.379 mm |
| Hub-to-tip ratio | rh / rt | 0.4815 |
| Tip speed | Ω rt | 11.310 m/s |
| Flow coefficient | Q / (Ω D³) | 0.04801 |
| Static head coefficient | Δps / (ρ Ω² D²) | 0.02428 |

The design model adds 1.944 Pa of annular dynamic pressure to the static target. This gives an ideal total rise of **16.850 Pa**. Section 7 explains the outlet-area convention used in the test procedure.

### 5.2 Mean-line analysis and radial equilibrium

[D2](1.%20Design/D2_mean_line_analysis_and_2d_cascade.ipynb) relates the velocity triangles to blade turning and diffusion. [D3](1.%20Design/D3_radial_equilibrium_equation.ipynb) extends that calculation across the span. The design must pass the specified flow through the annulus while maintaining positive axial velocity and sufficient room between blades.

The selected mixed vortex combines free and forced components.

$$
c_{\theta 2}(r)=K\left(\frac{1-\lambda}{r}+\lambda\frac{r}{r_m^2}\right)
$$

D4 carries forward **λ = 0.162584** and a chord regularisation length of **1.00 mm**. The resulting local axial speed rises from 1.116 m/s at the hub to 2.395 m/s at the tip. The RMS section therefore uses 1.824 m/s in CFD, slightly above the annular average.

### 5.3 Materials and structural interfaces

The following material descriptions are based on the manufacturer's specifications. The justification is an engineering interpretation of their function; numerical mechanical properties are not assumed without grade-specific data.

| Component | Material / technology | Engineering justification |
|---|---|---|
| Impeller (blades and polymer hub) | Sterrox® LCP GF30 | Dimensional stability, low creep and thermal expansion help preserve the small tip gap; strength and damping are useful under centrifugal loading and vibration. |
| Frame and integrated supports | PBT ABS GF30 (manufacturer designation) | Glass-fibre reinforcement supports stiffness and dimensional stability of the stationary structure. |
| Corner pads | Silicone rubber | Compliance helps reduce vibration transmission to the mounting structure. |
| Motor hub reinforcement and shaft | Metal; exact alloy not specified | Supports alignment and dimensional precision. |
| Bearing | SSO2 bearing system | Supports rotation and stable rotor positioning; detailed material composition not specified. |
| Motor and electronics | Exact material grades not specified | Provide electromagnetic drive and PWM speed regulation; no quantitative material model is assigned. |

The small tip clearance is particularly relevant to material selection because deformation of the impeller can reduce the available clearance, while a larger clearance increases leakage. No structural or material-property validation is claimed at this stage.

### 5.4 Blade sections and loading

The Noctua case in [D4, Section 4](1.%20Design/D4_blade_and_rotor_design.ipynb) uses 26 sections. Including drag in the loading balance changes the preferred camber factor from the preliminary 2.6 to **1.5**. The corrected configuration reduces the modelled mean drag coefficient by 4.09% against its baseline while preserving the required loading. This percentage applies to section drag. It cannot be interpreted as a fan efficiency gain.

| Station | Radius (mm) | Chord (mm) | Pitch (mm) | Solidity | Stagger (°) | Camber angle (°) | DF |
|---|---:|---:|---:|---:|---:|---:|---:|
| Hub | 26.000 | 36.955 | 18.151 | 2.036 | 71.496 | 11.730 | 0.499 |
| RMS | 42.379 | 11.876 | 29.586 | 0.401 | 70.951 | 23.174 | 0.383 |
| Tip | 54.000 | 9.956 | 37.699 | 0.264 | 70.921 | 23.174 | 0.335 |

The hub carries the highest diffusion factor. The stricter DF < 0.30 sensitivity target remains unmet at the three stations above. The large root chord also makes the hub the critical location for adjacent-blade clearance.

[Geometry](1.%20Design/Noctua_Export/Tables/Geometry.csv) · [Angles](1.%20Design/Noctua_Export/Tables/Angles.csv) · [Aerodynamics](1.%20Design/Noctua_Export/Tables/Aerodynamics.csv) · [Camber study](1.%20Design/Noctua_Export/Tables/Camber_study.csv)

### 5.5 CAD and clearance

The [refined clearance check](1.%20Design/Noctua_Export/Tables/Clearance_refined.csv) covers 509 radial samples. The smallest adjacent-section gap is 2.243 mm at the hub. This check addresses interference between neighbouring blades. Rotor-to-frame clearance and deformation under load require separate checks.

[Normalised RMS profile](1.%20Design/Noctua_Export/XYc/17_RMS.csv) · [3D section coordinates](1.%20Design/Noctua_Export/XYZ_mm/) · [CAD export](1.%20Design/CAD/Noctua_Export.zip) · [Rotor STEP](1.%20Design/CAD/Part%20Studio%201%20-%20Noctua_NF-A12x25_Rotor.step)

## 6. Computational fluid dynamics

Both studies use the RMS section at one operating condition.

### 6.1 Isolated profile

The [isolated-profile study](2.%20CFD/Profile%20Simulation.md) uses the corrected NACA 65-series section. The D4 reference uses a mean relative speed of 8.297 m/s and a chord Reynolds number of approximately 6,533.

| Quantity | D4 | Coarse | Medium | Fine | Fine vs D4 |
|---|---:|---:|---:|---:|---:|
| Lift coefficient | 0.5508 | 0.5267 | 0.4887 | 0.4780 | −13.21% |
| Drag coefficient | 0.0874 | 0.0903 | 0.0877 | 0.0938 | +7.28% |
| Lift-to-drag ratio | 6.299 | 5.833 | 5.572 | 5.096 | −19.11% |

The fine-grid convergence indices are 1.29% for lift and 5.55% for drag. Drag shows greater sensitivity to refinement. The isolated section excludes neighbouring blades, radial transport and tip leakage.

### 6.2 Periodic cascade

The [cascade model](2.%20CFD/Data/Cascade/README.md) represents one pitch at the RMS radius. Steady incompressible RANS with k–ω SST uses a stationary no-slip blade, periodic pitch boundaries and spanwise symmetry. The relative inlet components are (1.824, 8.876, 0) m/s. The outlet gauge pressure is zero. The inlet velocity magnitude of 9.06 m/s gives a chord Reynolds number near 7,000. Transition remains a source of uncertainty at this Reynolds number.

| Mesh | Cells | Δps (Pa) | Fx (mN) | Fy (mN) | Static passage efficiency |
|---|---:|---:|---:|---:|---:|
| Coarse | 43,300 | 9.755 | −8.048 | 3.338 | 49.74% |
| Medium | 87,400 | 13.171 | −10.766 | 3.674 | 61.02% |
| Fine | 168,700 | 10.909 | −9.079 | 3.304 | 56.19% |

![Medium-grid gauge pressure in the periodic RMS passage](2.%20CFD/Data/Cascade/figures/pressure.webp)

*Medium mesh, iteration 1,000. The leading-edge pressure rise and suction-side depression illustrate local blade loading.* [Relative velocity field](2.%20CFD/Data/Cascade/figures/velocity.webp)

The reported means cover iterations 801–1,000. Force and pressure monitors vary by less than 0.45%, yet the final pressure residuals exceed the requested tolerance of 10⁻⁶. The pressure rise falls by 17.17% between medium and fine grids after increasing on the first refinement. This reversal prevents a monotonic convergence estimate. The two-grid pressure GCI of 66.86% assumes second order and serves only as a diagnostic.

**Interpretation.** The 10.909 Pa fine-grid result describes a periodic section. The 14.906 Pa target describes a complete fan. Their difference cannot establish the rotor prediction error. Likewise, the passage efficiency uses mechanical work inferred from tangential force, whereas the bench uses electrical input.

**Reproduction.** Run [CFD_RMS_Final.ipynb](2.%20CFD/Data/Cascade/CFD_RMS_Final.ipynb) beside [Resultados.zip](2.%20CFD/Data/Cascade/Resultados.zip). Keep the inner archive compressed. [Monitor histories](2.%20CFD/Data/Cascade/figures/monitors.png)

### 6.3 Full rotor

The current CFD files cover one section and one flow condition. Full-rotor calculations would need to capture radial redistribution, hub and casing effects, and tip leakage over several flow rates before a numerical fan curve could be compared with the bench.

## 7. Experimental study

### 7.1 Test bench and instrumentation

The [experimental notebook](3.%20Experimental/Experimental.ipynb) documents a theoretical Category A installation under UNE-EN ISO 5801:2019. The fan draws air from a settling chamber and discharges freely. All values below are projected uncertainties. No measurements have been taken.

| Measurement | Proposed equipment | Use |
|---|---|---|
| Nozzle and chamber pressure | Two WIKA CPC2000 channels, 0–100 Pa | Flow and static pressure rise |
| Air properties | Vaisala PTB110, HMP60 and four-wire Class A Pt100 | Moist-air density |
| Speed | Two tachometer pulses per revolution and NI-9401 | Hold 2,000 rpm by PWM |
| Electrical power | 1 Ω shunt, 2:1 voltage divider and NI-9205 | Average terminal voltage and current |

A variable-speed blower and iris control the flow through a straightener, a 100 mm duct and a 300 mm cubic plenum. An elliptical 48.7 mm nozzle feeds the 300 × 300 × 350 mm chamber. Its predicted pressure drop is 30 Pa at the design flow. The screen and pressure plane lie 150 and 230 mm downstream of the nozzle. The fan discharges into at least 600 mm of free space.

### 7.2 Pressure and efficiency definitions

The bench calculates dynamic pressure using the circular outlet area of 0.009161 m² and a laboratory density of 1.189 kg/m³. At the reference flow this gives 1.14 Pa and a total pressure rise of about **16.04 Pa**. The design calculation uses the smaller annulus and a density of 1.20 kg/m³. Both use the same static target. Compare static pressure first, then reconcile areas and densities before comparing total pressures.

### 7.3 Uncertainty and proposed test points

The following relative uncertainties assume **±0.1 Pa per pressure channel**. The [WIKA CT 27.51 data sheet, page 2](https://www.wika.com/media/Data-sheets/Calibration/Pressure-controllers/ds_ct2751_en_co.pdf#page=2) specifies **±0.3 Pa** for the selected 0–1 mbar range.

| Flow (m³/h) | Fan pressure | Flow | Air power | Overall efficiency | Purpose |
|---|---:|---:|---:|---:|---|
| 45.6 | 0.85% | 1.23% | 1.50% | 1.51% | Design point |
| 70 | 1.25% | 1.22% | 1.75% | 1.76% | Provisional BEP proxy |
| 75 | 1.41% | 1.22% | 1.87% | 1.88% | Exploratory point |

Under the assumed error, the planned points from 26 through 70 m³/h meet the listed flow, fan pressure and air power limits. At 75 m³/h the pressure uncertainty exceeds 1.4%. With the specified ±0.3 Pa, the estimated fan pressure uncertainty reaches 1.96% at the design point and the chamber channel fails its criterion throughout the planned sweep. Instrument selection or calibration must establish the required accuracy before claiming compliance.

### 7.4 Operating procedure

1. Inspect the nozzle and seals, verify chamber uniformity and check instrument calibration.
2. Warm up and zero both pressure channels. Set 12 V and adjust PWM to 2,000 rpm.
3. Sweep from 75 to 26 m³/h. Repeat 45.6 m³/h at the beginning and end to assess repeatability.
4. Record at least 60 seconds at 1 Hz once stable. Save the raw readings, ambient conditions and calibration details.
5. Calculate flow, fan pressure, electrical input and efficiency at each point. Plot uncertainty bars and locate the maximum measured efficiency if the tested range brackets it.

## 8. Conclusions and open work

The current design defines 26 blade sections and a rotor CAD model. The RMS simulations quantify section loading, with appreciable grid sensitivity in the cascade. The experimental design identifies pressure accuracy as the main obstacle to a defensible full-fan comparison.

Full-rotor performance, the actual BEP and experimental validation remain open.

## 9. Use of artificial intelligence

Martí Buil Llorente, Team Leader and Design Expert, supervised the preparation of this document with assistance from OpenAI ChatGPT. The team used ChatGPT to organise the source material, draft and edit the English text, present equations and tables, and check consistency between the design, CFD and experimental sections.

ChatGPT also assisted with Python code and uncertainty calculations in the experimental notebook. Section 7 distinguishes the assumed pressure accuracy from the manufacturer's specification so readers can assess how that choice affects the conclusions.

The team retains responsibility for the engineering assumptions, technical decisions, interpretation of results and final submission. The linked notebooks, data files and simulation reports provide the basis for reviewing the results.
