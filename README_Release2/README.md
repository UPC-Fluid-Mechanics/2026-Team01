![Axial fan design for computer cooling · Team 01 · Release 2 · Perspective render of the nine-blade rotor from the project STEP model](assets/rotor.png)

**[Read the project report](PROJECT.md)** · [Rotor CAD](1.%20Design/CAD/) · [CFD results](2.%20CFD/Data/Cascade/README.md) · [Test bench](3.%20Experimental/Experimental.ipynb) · [Releases](https://github.com/UPC-Fluid-Mechanics/2026-Team01/releases)

# Axial fan for computer cooling

How should blade geometry vary from hub to tip to deliver **45.6 m³/h at a static pressure rise of 14.906 Pa**? We use the Noctua NF-A12x25 PWM as a commercial reference, design a nine-blade rotor, simulate a representative section and specify a bench for testing the complete fan.

| Design speed | Rotor diameter | Hub diameter | Blade span | Design sections |
|---:|---:|---:|---:|---:|
| 2,000 rpm | 108 mm | 52 mm | 28 mm | 26 |

The operating point comes from the reference fan curve. The redesigned rotor has yet to be tested.

## From design to verification

### 01 · Rotor design

The radial equilibrium calculation gives a local axial velocity of 1.116 m/s at the hub and 2.395 m/s at the tip. We vary chord and camber along the span to accommodate this change in flow. The resulting blade is widest at the root, where the minimum calculated gap between neighbouring blades is 2.24 mm.

| Section | Radius (mm) | Chord (mm) | Solidity | Camber angle |
|---|---:|---:|---:|---:|
| Hub | 26.00 | 36.96 | 2.036 | 11.73° |
| RMS | 42.38 | 11.88 | 0.401 | 23.17° |
| Tip | 54.00 | 9.96 | 0.264 | 23.17° |

[D1 · Scaling](1.%20Design/D1_fundamentals_and_dimensional_analysis.ipynb) → [D2 · Mean line](1.%20Design/D2_mean_line_analysis_and_2d_cascade.ipynb) → [D3 · Radial equilibrium](1.%20Design/D3_radial_equilibrium_equation.ipynb) → [D4 · Blade geometry](1.%20Design/D4_blade_and_rotor_design.ipynb)

[Download the rotor STEP model](1.%20Design/CAD/Part%20Studio%201%20-%20Noctua_NF-A12x25_Rotor.step) · [Section coordinates](1.%20Design/Noctua_Export/XYZ_mm/) · [Design tables](1.%20Design/Noctua_Export/Tables/)

### 02 · Computational fluid dynamics

At the root-mean-square (RMS) radius, we study the profile in isolation and in a periodic cascade. The cascade captures how neighbouring blades influence the flow. Three mesh resolutions reveal sensitivity in the predicted pressure rise, so the results describe local loading at one operating point. Full-rotor performance remains an open question.

![Gauge pressure around the RMS blade section in a periodic cascade](2.%20CFD/Data/Cascade/figures/pressure.webp)

*Gauge pressure on the medium mesh at iteration 1,000. Compare the low-pressure region along the suction side with the [relative velocity field](2.%20CFD/Data/Cascade/figures/velocity.webp).*

[Isolated profile](2.%20CFD/Profile%20Simulation.md) · [Cascade analysis](2.%20CFD/Data/Cascade/README.md) · [Post-processing notebook](2.%20CFD/Data/Cascade/CFD_RMS_Final.ipynb)

### 03 · Experimental design

The proposed Category A bench uses a 48.7 mm nozzle to measure flow and a chamber pressure tap manifold to estimate static pressure rise. The instrument choice matters at these low pressures. At the design point, the projected fan pressure uncertainty rises from **0.85% to 1.96%** when the assumed channel error of ±0.1 Pa is replaced by the specified ±0.3 Pa. The latter exceeds the 1.4% criterion.

[Instrumentation, uncertainty calculations and operating guide](3.%20Experimental/Experimental.ipynb) · [Pressure definitions and limitations](PROJECT.md#7-experimental-study)

## Reproduce the analysis

1. Download the repository from **Code → Download ZIP** and extract the outer archive. Keep the directory structure intact.
2. Open the notebooks in JupyterLab. For the rotor design, follow D1–D4 and use the Noctua project sections. The notebooks also contain course examples.
3. For cascade post-processing, keep [Resultados.zip](2.%20CFD/Data/Cascade/Resultados.zip) compressed beside the CFD notebook. Run the cells in order to reproduce the plots from the solver histories.
4. Run the experimental notebook with NumPy, pandas and Matplotlib to compare the two pressure instrument scenarios.

## Team 01

**Universitat Politècnica de Catalunya · ESEIAAT**  
Advanced Fluid Dynamic Design · 2026–2027

| Team member | Responsibility |
|---|---|
| Martí Buil Llorente | Team coordination, aerodynamic design and rotor CAD |
| Pau Pujol Montolio | CFD modelling and numerical analysis |
| Pol Sabaté Vilardell | Instrumentation, uncertainty analysis and test bench design |

[Release 0](https://github.com/UPC-Fluid-Mechanics/2026-Team01/tree/Release0) · [Release 1](https://github.com/UPC-Fluid-Mechanics/2026-Team01/tree/Release1) · [Release 2 report](PROJECT.md) · [Revision history](PROJECT.md#revision-history) · [Use of AI](PROJECT.md#9-use-of-artificial-intelligence)
