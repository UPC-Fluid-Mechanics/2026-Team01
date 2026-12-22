# Full-Fan CFD Simulation Report

## Scope and summary

This report documents the D1-D4 rotor design, the CFD geometry and setup, and the results for four fixed-flow operating points of the Noctua NF-A12x25-inspired fan. The surrounding axisymmetric fluid domain follows the approach shown in the C4 axial-fan exercise, with dimensions adapted to the project.

The four simulated flow rates were 35.0, 55.0, 70.0, and 77.0 m³/h, at 2000 rpm. The NF-A12x25 manufacturer pressure-flow curve, from which the D1-D4 design point was selected, is the comparison reference. The Experimental notebook documents a proposed test plan, but [PROJECT.md](../PROJECT.md) states that no measurements have been taken. The 77.0 m³/h CFD result is inconsistent with the reference curve and is treated as nonphysical in this report.

## Rotor design adopted from D1-D4

D1-D4 define a nine-blade rotor using the Noctua NF-A12x25 operating point. The principal rotor dimensions are:

| Quantity | Adopted value | Derivation or source |
|---|---:|---|
| Rotor tip diameter, \(D_t\) | 108 mm | D1/D2/D4 design input |
| Rotor tip radius, \(r_t\) | 54 mm | \(D_t/2\) |
| Hub diameter, \(D_h\) | 52 mm | D1/D2/D4 design input |
| Hub radius, \(r_h\) | 26 mm | \(D_h/2\) |
| Blade radial span | 28 mm | \(r_t-r_h\) |
| Number of blades, \(Z\) | 9 | D1/D2/D4 |
| Angular pitch | 40 deg | \(360^\circ/Z\) |
| RMS radius | 42.37924 mm | D1-D4 radial design |
| Rotor speed | 2000 rpm | D1/D4 operating point |

The flow annulus associated with these radii is:

$$
A=\pi(r_t^2-r_h^2)
=\pi(0.054^2-0.026^2)
=0.00703717\ \mathrm{m^2}.
$$

D4 defines a spanwise-varying blade, rather than a constant-section blade. Its hub, RMS and tip sections are summarized below:

| Station | Radius | Chord | Thickness |
|---|---:|---:|---:|
| Hub | 26.000 mm | 36.955 mm | 3.696 mm |
| RMS | 42.379 mm | 11.876 mm | 1.188 mm |
| Tip | 54.000 mm | 9.956 mm | 0.996 mm |

The D4 reconstruction contains 26 radial sections per blade and 401 coordinates per section. Nine blades are arranged at 40-degree pitch. The `XYZ_mm` coordinates are in millimetres, with the radial coordinates in the global \(X\)-\(Y\) plane and the axial coordinate in global \(Z\). This establishes global \(Z\) as the rotor axis for the domain and rotating-zone layout described below.

The reconstructed blade axial coordinates range from \(-6.5153\) to \(+5.8995\) mm, for a total axial extent of 12.4147 mm. The auxiliary hub used to visualize the D4 reconstruction is not a finalized motor-hub solid.

The source geometry and design calculations are in the [D1 notebook](../1.%20Design/D1_fundamentals_and_dimensional_analysis.ipynb), [D4 notebook](../1.%20Design/D4_blade_and_rotor_design.ipynb), [D4 geometry table](../1.%20Design/Noctua_Export/Tables/CAD.csv), and [D4 3D section exports](../1.%20Design/Noctua_Export/XYZ_mm/).

## Relationship to the commercial fan structure

The commercial fan frame is specified as 120 x 120 x 25 mm, or 27 mm including pads, with mounting holes 105 x 105 mm apart. These are overall dimensions; the D1-D4 design does not specify a complete inner casing, motor body, support-strut geometry, or final axial hub profile.

The project also records a separate Release-0 geometry assumption in [PROJECT.md](../PROJECT.md): 114 mm rotor diameter, 50 mm hub diameter, 0.5 mm nominal radial tip clearance, and an inferred 115 mm bore. This differs from the D1-D4 design basis of 108 mm rotor diameter and 52 mm hub diameter. The CFD CAD basis in this report follows D1-D4 so that the fluid domain corresponds to the designed rotor. The dimensions from the two bases have not been mixed.

The simplified C4-style domain is axisymmetric, whereas the real fan frame is square. The revolved model therefore represents an annular casing/plenum approximation and does not include the square outer frame, corner pads, or motor-support struts as detailed geometry.

## Fluid-domain layout

The meridional fluid-domain sketch follows the inlet plenum, transition, rotor passage, and downstream duct arrangement in C4. CAD boundary measurements give an inlet diameter of 432 mm and an outlet diameter of 112 mm. The selected circular edges are centred at \(Z=-180\) mm and \(Z=+208\) mm, respectively, giving 388 mm between the inlet and outlet planes.

| Feature | Modelled value | Basis |
|---|---:|---|
| Inlet-plenum radius | 216 mm | C4 inlet radius scaled by \(108/250\) |
| Inlet-plenum axial run | 172.8 mm | C4 axial run scaled by \(108/250\) |
| Transition/rotor axial offsets | 30.24 mm each | C4's 70 mm dimensions scaled by \(108/250\) |
| Transition fillet radius | 10.8 mm | C4's 25 mm radius scaled by \(108/250\) |
| Outlet-duct radius | 56 mm | Measured outlet diameter of 112 mm |
| Downstream duct extension | 112.32 mm | C4's 260 mm duct length scaled by \(108/250\) |
| Hub radius in the design basis | 26 mm | D1-D4 rotor design |

The CAD measurement tool reports an edge length of 1.357 m for the inlet circle and 0.352 m for the outlet circle. These are the circumferences of the selected circular edges, not axial duct lengths. The measured diameters and boundary-plane locations are shown below.

![Measured inlet boundary: 432 mm diameter, centre at Z = -180 mm](./Data/Domain_Inlet_Boundary.png)

![Measured outlet boundary: 112 mm diameter, centre at Z = +208 mm](./Data/Domain_Outlet_Boundary.png)

The C4 linear scale factor is:

$$
s=\frac{D_{\mathrm{project}}}{D_{\mathrm{C4}}}
=\frac{108}{250}
=0.432.
$$

The C4 reference values were 500 mm inlet radius, 400 mm inlet-plenum axial run, 70 mm axial offsets around the transition and rotor, 25 mm transition radius, 128 mm outlet radius, and 260 mm downstream extension. The measured 56 mm outlet radius is close to the scaled C4 value of 55.296 mm.

With a 54 mm rotor tip radius and a 56 mm duct radius, the model has a 2 mm radial blade-tip-to-duct gap. This is larger than the 0.5 mm nominal product clearance and represents an enlarged-gap approximation of the commercial fan casing. A 54.5 mm duct radius would correspond to a 0.5 mm gap for the D1-D4 rotor.

The C4 example uses a 250 mm rotor with a 32 mm hub radius, a 90 mm RMS radius, and five blades. Its domain dimensions have only been used as initial proportions. The C4 dimensions are not Noctua measurements.

## Air properties used

The material assignment used Newtonian air with the following properties. These values differ slightly from the rounded air-property assumptions used in the D1 design calculations.

| Property | Simulation value |
|---|---:|
| Density, \(\rho\) | 1.196 kg/m³ |
| Kinematic viscosity, \(\nu\) | \(1.529\times10^{-5}\) m²/s |
| Dynamic viscosity, \(\mu=\rho\nu\) | \(1.829\times10^{-5}\) Pa·s |

![Air material assignment and properties](./Data/Air_Material_Properties.png)

## Rotating-zone cylinder design

A separate cylindrical fluid region was dimensioned around the D4 rotor for a multiple-reference-frame (MRF) setup, following the C4 method. Since the D4 rotor axis is global \(Z\), the rotating-zone cylinder is aligned with global \(Z\) and centred on the shaft.

The CAD cylinder was created with the following settings:

| Cylinder parameter | CAD value | Basis |
|---|---:|---|
| Axis direction | Global \(Z\) | D4 rotor coordinate system |
| Centre \(X,Y\) | 0 mm, 0 mm | Shaft centre |
| Centre \(Z\) | 0 mm | Set at the model origin |
| Radius | 55 mm | 1 mm beyond the 54 mm blade-tip radius |
| Diameter | 110 mm | Twice the cylinder radius |
| Height | 23 mm | CAD setting, providing approximately 5 mm axial margin around the blade |
| Axial limits | \(Z=-11.5\) to \(+11.5\) mm | From centre and height |

The cylinder extends 1 mm radially beyond the blade-tip radius. Compared with the D4 blade axial limits (\(-6.5153\) to \(+5.8995\) mm), its end margins are approximately 4.985 mm on the negative-\(Z\) side and 5.601 mm on the positive-\(Z\) side. Its centre at \(Z=0\) is about 0.308 mm offset from the midpoint of the blade extent.

With the 56 mm duct radius, the 55 mm MRF cylinder is 1 mm inside the stationary duct wall and extends 1 mm beyond the 54 mm blade-tip radius. A 55 mm MRF radius would intersect a 54.5 mm shroud radius, so the MRF boundary and casing dimensions would need adjustment together if the nominal 0.5 mm tip gap were modelled.

The CAD cylinder setup used for the rotating region is shown below.

![CAD view and settings for the full-fan MRF cylinder](./Data/MRF_Cylinder_Setup.png)

## Full-fan mesh

The full-fan mesh was generated with the Standard algorithm, automatic sizing, automatic curvature, and fineness level 5. The mesh contains 715,355 volume elements, with local refinement around the rotor, blades, hub, and rotating-zone region and coarser cells in the larger surrounding domain.

A mesh-refinement sensitivity study was not part of this simulation; including one would improve confidence in the pressure and flow predictions.

![Full-fan mesh, Standard algorithm, fineness 5](./Data/Full_Fan_Mesh_Level_5.png)

## Operating conditions and reference data

### Manufacturer curve and experimental test plan

The comparison reference is the NF-A12x25 manufacturer pressure-flow curve reproduced in [PROJECT.md, Section 3.2](../PROJECT.md). The detailed operating-point table in [Experimental.ipynb, Section 5.6](../3.%20Experimental/Experimental.ipynb) is part of the proposed test-bench plan. Its flow, chamber-pressure, nozzle-pressure, and Reynolds-number values are planned settings derived from the reference curve, not measurements of the redesigned rotor. The project records that no experimental measurements have been taken.

### Simulated cases and boundary conditions

Four fixed-flow cases were simulated, at target flow rates of \(0.009722\), \(0.015278\), \(0.019444\), and \(0.021389\ \mathrm{m^3/s}\) (35, 55, 70, and 77 m³/h). Each used a rotor speed of 2000 rpm (209.44 rad/s) about global \(Z\). The inlet velocity was axial only, and the outlet static gauge pressure was set to 0 Pa. The target inlet velocities were based on the large inlet boundary area; the rotor-annulus velocities in the reference table below are not the applied inlet velocities.

The CFD fan-static quantity was calculated following C5 as \(\Delta p_s=p_{s,2}-p_{0,1}\), using outlet static pressure and inlet total pressure. It is compared with the manufacturer fan-static-pressure curve; it is not a comparison with measured performance of the redesigned rotor.

The nozzle \(\Delta p\) values and \(Re_d\) in the experimental notebook describe the proposed flow-measurement apparatus, not the CFD fan boundary conditions or rotor Reynolds number. Its uncertainty values are projections for the planned bench, not uncertainties from completed measurements.

D1-D4 adopts the 45.6 m³/h, 14.906 Pa point from the same manufacturer curve; no measured bench curve is available for comparison.

The [D1 notebook](../1.%20Design/D1_fundamentals_and_dimensional_analysis.ipynb) and [PROJECT.md](../PROJECT.md) give the five manufacturer-curve reference points at approximately 2000 rpm. They span shut-off to free delivery, with the 45.6 m³/h point used as the D1-D4 design point. The annular area used to convert flow to rotor-plane velocity follows the [D2 mean-line analysis](../1.%20Design/D2_mean_line_analysis_and_2d_cascade.ipynb).

| Case | Reference flow \(Q\) | \(Q\) (m³/s) | Reference static pressure rise \(\Delta p_s\) | Mean axial velocity at rotor annulus |
|---|---:|---:|---:|---:|
| Shut-off limit | 0 m³/h | 0 | 2.34 mmH₂O = 22.948 Pa | 0 m/s |
| Low-flow point | 18.7 m³/h | 0.005194 | 1.92 mmH₂O = 18.829 Pa | 0.738 m/s |
| Design point | 45.6 m³/h | 0.012667 | 1.52 mmH₂O = 14.906 Pa | 1.800 m/s |
| High-flow point | 76.5 m³/h | 0.021250 | 0.87 mmH₂O = 8.532 Pa | 3.020 m/s |
| Free-delivery limit | 102.1 m³/h | 0.028361 | 0 mmH₂O = 0 Pa | 4.030 m/s |

The equivalent annulus velocities use the D1-D2 flow area \(A=\pi(0.054^2-0.026^2)=0.00703717\ \mathrm{m^2}\), with \(V_x=Q/A\). They describe mean velocity through the rotor annulus, not the inlet velocity over the much larger plenum opening.

### Relation to the C4 pressure-driven method

Unlike the pressure-driven C4 example, which determines flow from the imposed pressure conditions and system resistance, the cases reported here prescribed the inlet flow and measured the resulting pressure. The resulting points characterize the four simulated flow conditions; they do not represent a complete system operating curve.

## Post-processing method

The post-processing followed [C5: Post-processing and performance curves](https://github.com/UPC-Fluid-Mechanics/AdvancedFluidDynamicDesign-AxialFan/blob/main/2_CFD/C5_postprocessing_and_performance_curves.ipynb), adapted to the project rotor axis. C5's example uses \(X\) as the rotor axis; the project model uses global \(Z\), so the axial velocity and rotor moment components used here are \(U_z\) and \(M_z\). The monitor exports contain 1,000 iteration samples per run, and the reported monitor values are means over the final 50 samples.

The inlet flow estimate used the 432 mm inlet diameter and area-averaged axial inlet velocity. Inlet total pressure was estimated from the monitored static gauge pressure and inlet kinetic pressure. The fan-static quantity followed C5, \(\Delta p_s=p_{s,2}-p_{0,1}\), with outlet static pressure set to 0 Pa gauge. Outlet total pressure was estimated from the outlet static pressure and squared area-averaged velocity components. Because the exports contain area-averaged components rather than an area average of local total pressure, the resulting total-pressure rises are estimates; spatial nonuniformity and swirl are not fully represented.

Rotor mechanical power and total efficiency were calculated as:

$$
\Delta p_0=\overline{p_{0,2}}-\overline{p_{0,1}},
\qquad
\omega=\frac{2\pi N}{60},
\qquad
P_m=|M_z|\,\omega,
\qquad
\eta_t=\frac{Q\,\Delta p_0}{P_m}.
$$

Here \(P_m\) is mechanical shaft power inferred from the rotor moment, not electrical input power. The manufacturer curve is a product-level reference, whereas the CFD fan-static value follows the C5 inlet-total/outlet-static definition. The proposed experimental pressure definitions are documented in the Experimental notebook, but no bench measurements are available for a station-matched validation.

The four simulated flow rates provide a partial P–Q comparison, not a complete characteristic from shut-off to free delivery. No BEP was identified from this limited set. The estimated total-pressure rise also affects the calculated efficiency; direct area-averaged total-pressure output would improve those estimates. The available monitors did not include spanwise velocity profiles at hub, RMS, and tip, so detailed D2 velocity-triangle and D3 radial-equilibrium comparisons were outside this report.

## Flow visualization and operating-point results

The available flow-field images show the 55 m³/h case. The axial-velocity contour shows the \(Z\)-velocity component on a meridional section through the plenum, rotor, and downstream duct; its colour scale ranges from \(-4.084\) to \(+4.986\ \mathrm{m/s}\).

### Axial-velocity field at \(Q=0.015278\ \mathrm{m^3/s}\)

This result corresponds to the 55.0 m³/h manufacturer-curve reference and proposed test point, and shows the axial-flow distribution through the rotor and outlet.

![Axial velocity component \(U_z\) for the \(Q=0.015278\ \mathrm{m^3/s}\) run](./Data/Velocity_Z_Q_55m3h.png)

### Particle tracing for the same operating point

Particle paths are coloured by velocity magnitude, with a displayed range of 0–11.31 m/s. The paths show flow from the plenum through the rotor and turned, helical trajectories in the downstream duct. This visualization is qualitative.

![Particle tracing coloured by velocity magnitude for the \(Q=0.015278\ \mathrm{m^3/s}\) run](./Data/Particle_Tracing_Q_55m3h.png)

### Results for \(Q=0.009722\ \mathrm{m^3/s}\)

The monitor exports correspond to the 35.0 m³/h case. Values below are means of the final 50 of 1,000 iteration samples:

| Monitor | Last-50-sample mean | Export |
|---|---:|---|
| Inlet static gauge pressure, \(\overline{p_{s,1}}\) | \(-7.29216\) Pa | [Inlet pressure CSV](./Data/Full%20Fan/p_AreaAverageInlet_0.009722m3s.csv) |
| Inlet axial velocity, \(\overline{U_{z,1}}\) | \(0.0663361\) m/s | [Inlet \(U_z\) CSV](./Data/Full%20Fan/Uz_AreaAverageInlet_0.009722m3s.csv) |
| Outlet \(X\)-velocity, \(\overline{U_{x,2}}\) | \(0.0190752\) m/s | [Outlet \(U_x\) CSV](./Data/Full%20Fan/Ux_AreaAverageOutlet_0.009722m3s.csv) |
| Outlet \(Y\)-velocity, \(\overline{U_{y,2}}\) | \(-0.0032866\) m/s | [Outlet \(U_y\) CSV](./Data/Full%20Fan/Uy_AreaAverageOutlet_0.009722m3s.csv) |
| Outlet axial velocity, \(\overline{U_{z,2}}\) | \(1.0596462\) m/s | [Outlet \(U_z\) CSV](./Data/Full%20Fan/Uz_AreaAverageOutlet_0.009722m3s.csv) |
| Rotor pressure moment about \(Z\) | \(-0.001169179\) N·m | [Rotor moment CSV](./Data/Full%20Fan/Forces%20and%20moments_Rotor_0.009722m3s.csv) |
| Rotor viscous moment about \(Z\) | \(-0.000123419\) N·m | [Rotor moment CSV](./Data/Full%20Fan/Forces%20and%20moments_Rotor_0.009722m3s.csv) |
| Rotor total moment about \(Z\), \(\overline{M_z}\) | \(-0.001292598\) N·m | [Rotor moment CSV](./Data/Full%20Fan/Forces%20and%20moments_Rotor_0.009722m3s.csv) |

Using the measured inlet area \(A_1=0.146574\ \mathrm{m^2}\):

$$
Q_1=A_1\overline{U_{z,1}}
=0.146574(0.0663361)
=0.00972316\ \mathrm{m^3/s}
=35.0034\ \mathrm{m^3/h}.
$$

This agrees closely with the \(0.009722\ \mathrm{m^3/s}\) target. Using the rounded 112 mm outlet diameter gives an outlet-flow estimate of \(Q_2=0.0104397\ \mathrm{m^3/s}=37.5828\ \mathrm{m^3/h}\), about 7.38% above target. Because this estimate uses the nominal circular area, the exact monitored-face area or a direct flow monitor would improve the mass-balance comparison.

The static-to-static boundary difference is:

$$
\Delta p_{s-s,\mathrm{boundary}}
=0-(-7.29216)
=7.29216\ \mathrm{Pa}.
$$

Assuming uniform axial velocity at the inlet, the estimated inlet total pressure and C5 fan-static quantity are:

$$
\overline{p_{0,1}}
\approx-7.29216+\frac{1.196}{2}(0.0663361)^2
=-7.28953\ \mathrm{Pa},
\qquad
\Delta p_{s,\mathrm{C5}}
=p_{s,2}-p_{0,1}
=7.28953\ \mathrm{Pa}.
$$

Using the area-averaged outlet velocity components gives the estimated outlet total pressure and total-pressure rise:

$$
\overline{p_{0,2}}_{\mathrm{estimate}}
=\frac{1.196}{2}\left[
(0.0190752)^2+(-0.0032866)^2+(1.0596462)^2
\right]
=0.67169\ \mathrm{Pa},
\qquad
\Delta p_{0,\mathrm{estimate}}
=0.67169-(-7.28953)
=7.96122\ \mathrm{Pa}.
$$

At \(N=2000\ \mathrm{rpm}\), the total rotor moment gives:

$$
\omega=\frac{2\pi(2000)}{60}=209.44\ \mathrm{rad/s},
\qquad
P_m=|\overline{M_z}|\omega
=0.001292598(209.44)
=0.27072\ \mathrm{W}.
$$

The estimated total-pressure rise and rotor moment give an efficiency estimate of \(\eta_{t,\mathrm{estimate}}\approx28.6\%\). A direct area-average of local total pressure and clearer documentation of the moment reference and selected surfaces would improve this efficiency estimate.

### Results for \(Q=0.015278\ \mathrm{m^3/s}\)

The monitor CSVs contain 1,000 iteration samples each. The values below are means of the final 50 samples.

| Monitor | Last-50-sample mean | Export |
|---|---:|---|
| Inlet static gauge pressure, \(\overline{p_{s,1}}\) | \(-3.6401\) Pa | [INLET_p_0.015278m3s.csv](./Data/Full%20Fan/INLET_p_0.015278m3s.csv) |
| Inlet axial velocity, \(\overline{U_{z,1}}\) | \(0.1042463\) m/s | [Uz-AreaAverageINLET CSV](./Data/Full%20Fan/Uz-AreaAverageINLET_%200.015278m3s.csv) |
| Outlet \(X\)-velocity, \(\overline{U_{x,2}}\) | \(0.0062660\) m/s | [Ux outlet CSV](./Data/Full%20Fan/Ux_AreaAverageOutlet_0.015278m3s.csv) |
| Outlet \(Y\)-velocity, \(\overline{U_{y,2}}\) | \(-0.0027947\) m/s | [Uy outlet CSV](./Data/Full%20Fan/Uy_AreaAverageOutlet_0.015278m3s.csv) |
| Outlet axial velocity, \(\overline{U_{z,2}}\) | \(1.5922950\) m/s | [Uz outlet CSV](./Data/Full%20Fan/Uz_AreaAverageOutlet_0.015278m3s.csv) |
| Rotor total moment about \(Z\), \(\overline{M_z}\) | \(-0.001243139\) N·m | [Rotor force and moment CSV](./Data/Full%20Fan/Forces%20and%20moments_Rotor_0.015278m3s.csv) |

Using the measured 432 mm inlet diameter, the inlet area is \(A_1=\pi(0.216)^2=0.146574\ \mathrm{m^2}\). The imposed inlet velocity gives:

$$
Q_1=A_1\overline{U_{z,1}}
=0.146574(0.1042463)
=0.0152798\ \mathrm{m^3/s}
=55.007\ \mathrm{m^3/h}.
$$

This agrees closely with the \(0.015278\ \mathrm{m^3/s}\) target. Using the rounded 112 mm outlet diameter gives \(A_2=\pi(0.056)^2=0.0098520\ \mathrm{m^2}\) and an estimated \(Q_2=A_2\overline{U_{z,2}}=0.0156873\ \mathrm{m^3/s}\), about 2.68% above target. The exact monitored-face area or a direct volume/mass-flow monitor would improve this outlet-flow cross-check.

With the outlet static gauge pressure set to zero, the static-to-static difference between the monitored inlet and outlet boundaries is:

$$
\Delta p_{s-s,\mathrm{boundary}}
=p_{s,2}-p_{s,1}
=0-(-3.6401)
=3.6401\ \mathrm{Pa}.
$$

This static-to-static difference is not the C5 fan-static quantity \(p_{s,2}-p_{0,1}\).

The inlet boundary prescribed velocity only in \(Z\), and its monitor was constant over the recorded samples. Assuming uniform axial inlet velocity with no transverse components, inlet total pressure was estimated from static pressure and kinetic pressure:

$$
\overline{p_{0,1}}
\approx\overline{p_{s,1}}+\frac{\rho}{2}\overline{U_{z,1}}^2
=-3.6401+\frac{1.196}{2}(0.1042463)^2
=-3.6336\ \mathrm{Pa}.
$$

The C5 fan-static quantity for this case is therefore:

$$
\Delta p_{s,\mathrm{C5}}
=p_{s,2}-p_{0,1}
=0-(-3.6336)
=3.6336\ \mathrm{Pa}.
$$

At the outlet, the static gauge pressure is zero. Squaring the area-averaged velocity components gives an estimated outlet total pressure:

$$
\overline{p_{0,2}}_{\mathrm{estimate}}
=0+\frac{\rho}{2}\left(
\overline{U_{x,2}}^2+\overline{U_{y,2}}^2+\overline{U_{z,2}}^2
\right)
\approx1.5162\ \mathrm{Pa},
\qquad
\Delta p_{0,\mathrm{estimate}}\approx1.5162-(-3.6336)=5.1498\ \mathrm{Pa}.
$$

This estimate is not the area average of local total pressure: the exports contain area-averaged velocity components, so spatial velocity variation and swirl that cancels in the component averages are not represented. A direct outlet total-pressure monitor or an area average of local \(U_x^2+U_y^2+U_z^2\) would improve the \(\Delta p_0\) estimate.

The rotor monitor's final-50-sample mean total moment is \(\overline{M_z}=-0.001243139\ \mathrm{N\,m}\) (pressure contribution \(-0.001079647\ \mathrm{N\,m}\), viscous contribution \(-0.000163492\ \mathrm{N\,m}\)). The simulated speed was \(N=2000\ \mathrm{rpm}\):

$$
\omega=\frac{2\pi(2000)}{60}=209.44\ \mathrm{rad/s},
\qquad
P_m=|\overline{M_z}|\omega
=0.001243139(209.44)
=0.26036\ \mathrm{W}.
$$

Using the inlet-flow and total-pressure estimates gives:

$$
\eta_{t,\mathrm{estimate}}
=\frac{Q_1\Delta p_{0,\mathrm{estimate}}}{P_m}
=\frac{0.0152798(5.1498)}{0.26036}
\approx0.302\;(30.2\%).
$$

This value uses the outlet total-pressure estimate from area-averaged velocity components; a direct total-pressure average and documented moment reference and surface selection would improve confidence.

### Results for \(Q=0.019444\ \mathrm{m^3/s}\)

The monitor exports correspond to the 70.0 m³/h case. Values below are means of the final 50 of 1,000 iteration samples:

| Monitor | Last-50-sample mean | Export |
|---|---:|---|
| Inlet static gauge pressure, \(\overline{p_{s,1}}\) | \(0.77156\) Pa | [Inlet pressure CSV](./Data/Full%20Fan/p_AreaAverageInlet_0.019444m3s.csv) |
| Inlet axial velocity, \(\overline{U_{z,1}}\) | \(0.1326722\) m/s | [Inlet \(U_z\) CSV](./Data/Full%20Fan/Uz_AreaAverageInlet_0.019444m3s.csv) |
| Outlet \(X\)-velocity, \(\overline{U_{x,2}}\) | \(0.0073643\) m/s | [Outlet \(U_x\) CSV](./Data/Full%20Fan/Ux_AreaAverage_Outlet_0.019444m3s.csv) |
| Outlet \(Y\)-velocity, \(\overline{U_{y,2}}\) | \(-0.0011831\) m/s | [Outlet \(U_y\) CSV](./Data/Full%20Fan/Uy_AreaAverage_Outlet_0.019444m3s.csv) |
| Outlet axial velocity, \(\overline{U_{z,2}}\) | \(1.9925503\) m/s | [Outlet \(U_z\) CSV](./Data/Full%20Fan/Uz_AreaAverage_Outlet_0.019444m3s.csv) |
| Rotor total moment about \(Z\), \(\overline{M_z}\) | \(-0.000994246\) N·m | [Rotor moment CSV](./Data/Full%20Fan/Forces%20and%20moments_rotor_0.019444m3s.csv) |

Using the same measured inlet area \(A_1=0.146574\ \mathrm{m^2}\):

$$
Q_1=A_1\overline{U_{z,1}}
=0.146574(0.1326722)
=0.0194463\ \mathrm{m^3/s}
=70.007\ \mathrm{m^3/h}.
$$

This agrees closely with the \(0.019444\ \mathrm{m^3/s}\) target. With the rounded 112 mm outlet diameter, \(A_2=0.0098520\ \mathrm{m^2}\), so \(Q_2=A_2\overline{U_{z,2}}=0.0196307\ \mathrm{m^3/s}\), about 0.96% above target. The exact open area or a direct flow monitor would provide a better outlet-flow comparison.

The static-to-static difference between the outlet boundary at 0 Pa gauge and the inlet monitor is:

$$
\Delta p_{s-s,\mathrm{boundary}}
=0-0.77156
=-0.77156\ \mathrm{Pa}.
$$

This static-to-static difference is not the C5 fan-static quantity \(p_{s,2}-p_{0,1}\).

Assuming uniform axial inlet velocity and using the area-averaged outlet velocity components gives the following estimates:

$$
\overline{p_{0,1}}
\approx0.77156+\frac{1.196}{2}(0.1326722)^2
=0.78209\ \mathrm{Pa},
$$

Therefore, the C5 fan-static quantity for this case is:

$$
\Delta p_{s,\mathrm{C5}}
=p_{s,2}-p_{0,1}
=0-0.78209
=-0.78209\ \mathrm{Pa}.
$$

$$
\overline{p_{0,2}}_{\mathrm{estimate}}
\approx\frac{1.196}{2}\left[
(0.0073643)^2+(-0.0011831)^2+(1.9925503)^2
\right]
=2.37425\ \mathrm{Pa},
\qquad
\Delta p_{0,\mathrm{estimate}}\approx1.59216\ \mathrm{Pa}.
$$

As with the other cases, the total-pressure rise is an estimate based on area-averaged components rather than an area average of local speed squared.

The rotor moment monitor gives a final-50-sample mean pressure contribution of \(-0.000827216\ \mathrm{N\,m}\), a viscous contribution of \(-0.000167031\ \mathrm{N\,m}\), and a total \(Z\)-moment of \(-0.000994246\ \mathrm{N\,m}\). The simulated speed was \(N=2000\ \mathrm{rpm}\):

$$
\omega=\frac{2\pi(2000)}{60}=209.44\ \mathrm{rad/s},
\qquad
P_m=|\overline{M_z}|\omega
=0.000994246(209.44)
=0.20823\ \mathrm{W}.
$$

Using the inlet-flow and total-pressure estimates:

$$
\eta_{t,\mathrm{estimate}}
=\frac{Q_1\Delta p_{0,\mathrm{estimate}}}{P_m}
=\frac{0.0194463(1.59216)}{0.20823}
\approx0.149\;(14.9\%).
$$

This value uses total pressure derived from area-averaged outlet velocity components and assumes the moment monitor represents all rotating rotor surfaces about the shaft axis at the model origin. A direct total-pressure average and documented moment selection would improve confidence.

### Results for \(Q=0.021389\ \mathrm{m^3/s}\)

The \(0.021389\ \mathrm{m^3/s}\) monitor exports correspond to the 77.0 m³/h case. The following values are means of the final 50 of 1,000 iteration samples:

| Monitor | Last-50-sample mean | Export |
|---|---:|---|
| Inlet static gauge pressure, \(\overline{p_{s,1}}\) | \(3.36152\) Pa | [Inlet pressure CSV](./Data/Full%20Fan/p_AreaAverageInlet_0.021389m3s.csv) |
| Inlet axial velocity, \(\overline{U_{z,1}}\) | \(0.1459435\) m/s | [Inlet \(U_z\) CSV](./Data/Full%20Fan/Uz_AreaAverageInlet_0.021389m3s.csv) |
| Outlet \(X\)-velocity, \(\overline{U_{x,2}}\) | \(0.0014425\) m/s | [Outlet \(U_x\) CSV](./Data/Full%20Fan/Ux_AreaAverageOutlet_0.021389m3s.csv) |
| Outlet \(Y\)-velocity, \(\overline{U_{y,2}}\) | \(-0.0099777\) m/s | [Outlet \(U_y\) CSV](./Data/Full%20Fan/Uy_AreaAverageOutlet_0.021389m3s.csv) |
| Outlet axial velocity, \(\overline{U_{z,2}}\) | \(2.1792043\) m/s | [Outlet \(U_z\) CSV](./Data/Full%20Fan/Uz_AreaAverageOutlet_0.021389m3s.csv) |
| Rotor pressure moment about \(Z\) | \(-0.000663117\) N·m | [Rotor moment CSV](./Data/Full%20Fan/Forces%20and%20moments_Rotor_0.021389m3s.csv) |
| Rotor viscous moment about \(Z\) | \(-0.000165404\) N·m | [Rotor moment CSV](./Data/Full%20Fan/Forces%20and%20moments_Rotor_0.021389m3s.csv) |
| Rotor total moment about \(Z\), \(\overline{M_z}\) | \(-0.000828521\) N·m | [Rotor moment CSV](./Data/Full%20Fan/Forces%20and%20moments_Rotor_0.021389m3s.csv) |

Using the same measured inlet area \(A_1=0.146574\ \mathrm{m^2}\):

$$
Q_1=A_1\overline{U_{z,1}}
=0.146574(0.1459435)
=0.0213915\ \mathrm{m^3/s}
=77.0096\ \mathrm{m^3/h}.
$$

This is within 0.012% of the \(0.021389\ \mathrm{m^3/s}\) target. With the rounded 112 mm outlet diameter, the estimated outlet flow is \(Q_2=0.0214696\ \mathrm{m^3/s}=77.2905\ \mathrm{m^3/h}\), about 0.38% above target. The exact monitored-face area or a direct flow monitor would improve this outlet-flow estimate.

The static-to-static boundary difference is:

$$
\Delta p_{s-s,\mathrm{boundary}}
=0-3.36152
=-3.36152\ \mathrm{Pa}.
$$

Assuming uniform axial velocity at the inlet, the estimated inlet total pressure and C5 fan-static quantity are:

$$
\overline{p_{0,1}}
\approx3.36152+\frac{1.196}{2}(0.1459435)^2
=3.37425\ \mathrm{Pa},
\qquad
\Delta p_{s,\mathrm{C5}}
=p_{s,2}-p_{0,1}
=-3.37425\ \mathrm{Pa}.
$$

Using the area-averaged outlet velocity components gives an estimated outlet total pressure and total-pressure rise:

$$
\overline{p_{0,2}}_{\mathrm{estimate}}
=\frac{1.196}{2}\left[
(0.0014425)^2+(-0.0099777)^2+(2.1792043)^2
\right]
=2.83992\ \mathrm{Pa},
\qquad
\Delta p_{0,\mathrm{estimate}}
=2.83992-3.37425
=-0.53433\ \mathrm{Pa}.
$$

The outlet \(U_x\) and \(U_y\) area-average monitors vary over the final 50 iterations (standard deviations about \(0.0100\) and \(0.0093\ \mathrm{m/s}\)), indicating some residual monitor variation at this operating point. The total-pressure rise is an estimate based on squared area-averaged components rather than an area average of local total pressure; a direct local-pressure average would improve this result.

At \(N=2000\ \mathrm{rpm}\), the shaft power from the total rotor moment is:

$$
\omega=\frac{2\pi(2000)}{60}=209.44\ \mathrm{rad/s},
\qquad
P_m=|\overline{M_z}|\omega
=0.000828521(209.44)
=0.17353\ \mathrm{W}.
$$

Applying the same efficiency formula gives \(\eta_{t,\mathrm{estimate}}\approx-6.6\%\). This negative value is not a physically meaningful fan efficiency and is excluded from the performance comparison.

At this 77 m³/h operating point, the computed behavior is not understood. The negative C5 fan-static pressure and estimated total-pressure rise conflict with the positive pressure rise shown by the design and manufacturer references. This CFD result is therefore considered nonphysical and not representative of the real fan; its cause has not been identified.

### Operating-point comparison

The graph compares the manufacturer static-pressure curve and the D1 design point with the four CFD runs. The plotted manufacturer curve is a commercial-product reference, not measured performance of the redesigned rotor. The CFD fan-static points use the C5 definition \(p_{s,2}-p_{0,1}\); the total-pressure estimates are a separate series and are not interchangeable with \(p_{fs}\). Connecting lines between the CFD points are visual guides, not fitted performance curves.

![Full-fan operating points and pressure-flow references at 2000 rpm](./Data/Full_Fan_Operating_Points.png)

### Comparison with design and manufacturer reference

D1 selects the \(45.6\ \mathrm{m^3/h}\), \(14.9061\ \mathrm{Pa}\) manufacturer-curve point as its design target and calculates an idealized total rise of \(16.8500\ \mathrm{Pa}\) (D1 assumes aerodynamic efficiency \(\eta=1\)). Linear interpolation of the five manufacturer points in PROJECT.md gives static-pressure references of approximately \(16.45\), \(12.97\), \(9.87\), and \(8.36\ \mathrm{Pa}\) at the actual CFD flow rates of \(35.003\), \(55.007\), \(70.007\), and \(77.010\ \mathrm{m^3/h}\).

The C5 CFD fan-static estimates are \(7.2895\), \(3.6336\), \(-0.7821\), and \(-3.3743\ \mathrm{Pa}\) at those flow rates. They are approximately \(9.16\), \(9.33\), \(10.65\), and \(11.74\ \mathrm{Pa}\) below the interpolated manufacturer curve. The Experimental notebook's uncertainty budget is projected for the proposed test bench and does not describe completed measurements, so it is not used to characterize this gap. The earlier static-to-static calculations differed from the C5 values by only about 0.0026, 0.0065, 0.0105, and 0.0127 Pa. The pressure-definition correction is necessary for consistency but does not explain the large discrepancy. D1's total-pressure result is an idealized design calculation; the CFD total-pressure values are estimates derived from area-averaged velocity components, not substitutes for the static-pressure comparison.

At the 45.6 m³/h design point, PROJECT.md's proposed-bench calculation estimates a total-pressure rise of about \(16.04\ \mathrm{Pa}\) using an outlet area of \(0.009161\ \mathrm{m^2}\) and air density of \(1.189\ \mathrm{kg/m^3}\). D1's idealized \(16.850\ \mathrm{Pa}\) total rise uses the smaller rotor annulus and a density of \(1.20\ \mathrm{kg/m^3}\). These totals use different area and density conventions and are not directly comparable; the CFD total-pressure rises are also estimates from area-averaged velocity components. The pressure-flow comparison in this report therefore focuses on static pressure.

The available CFD and reference data do not establish the cause of the pressure gap. The manufacturer curve is specified at 2000 rpm, matching the CFD runs and the proposed bench condition, but it describes the commercial fan rather than the redesigned rotor in the simplified CFD domain. The bench's pressure definitions are documented in the Experimental notebook; because no measurements have been taken, a measured, station-matched comparison is not yet available. Documenting the MRF rotation direction and rotor assignment, and reviewing residual and monitor histories, would strengthen interpretation. Outlet-flow estimates use the nominal 112 mm diameter; the exact open area or direct flow measurements would improve the mass-balance comparison. A direct area-averaged outlet total-pressure result would improve the total-pressure and efficiency estimates. The simplified axisymmetric casing and 2 mm tip gap may also contribute to differences, but the available evidence does not isolate a cause.

## Study limitations and possible refinements

Four fixed-flow cases were simulated and compared with the five-point manufacturer curve. This is a partial P–Q comparison; it does not define the complete fan characteristic or a BEP. The 77 m³/h point is excluded as nonphysical and remains unexplained. The experimental notebook documents a proposed test plan, but no test measurements are available to validate the CFD results.

The model represents a simplified axisymmetric casing rather than the square commercial frame, and its tip gap is larger than the nominal product clearance. A mesh-refinement study, a more detailed casing and tip-gap representation, direct total-pressure averaging, and additional radial flow-field data could improve agreement and help interpret the results. These refinements were outside the scope of the completed simulation.

## Conclusion

The completed full-fan CFD study documented the D1-D4 nine-blade rotor in the adapted C4-style domain and evaluated four fixed-flow cases at 2000 rpm. The 35, 55, and 70 m³/h cases produced positive C5 fan-static pressure and estimated total-pressure rise, but their fan-static estimates were substantially below the manufacturer reference curve. The 77 m³/h result showed negative pressure rise and was judged nonphysical. No experimental measurements are available, and the discrepancy's cause remains unidentified; the report's comparisons and estimates are interpreted in light of the model geometry, available monitor definitions, and the possible refinements noted above.
