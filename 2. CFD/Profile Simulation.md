# RMS Airfoil Profile Simulation

## Purpose and scope

This report defines the isolated airfoil calculation for the Noctua NF-A12x25 design. The modeled section is the RMS blade section produced by the Noctua design work in D1-D4. Its purpose is to assess the section's pressure loading, lift, drag and boundary-layer behavior before adding cascade and full-rotor effects.

The simulation follows the isolated-profile method in the C2 boundary-layer and GCI exercise. It is not a full-fan performance prediction: blade-to-blade interaction, radial flow variation, rotation, tip leakage and hub effects are excluded.

## Noctua design basis

The following values are from the Noctua-specific design calculations and exports, rather than the separate example fan cases in D1-D4.

| Quantity | Adopted value | Design origin |
|---|---:|---|
| Rotor diameter used by D3-D4 | 108 mm | Noctua geometry |
| Hub diameter | 52 mm | Noctua geometry |
| Tip radius | 54 mm | Derived from rotor diameter |
| Hub radius | 26 mm | Derived from hub diameter |
| Number of blades | 9 | Noctua design |
| RMS radius | 42.37924 mm | \(r_\mathrm{RMS}=\sqrt{(r_h^2+r_t^2)/2}\) |
| Blade span | 28 mm | \(r_t-r_h\) |
| Rotational speed | 2000 rpm | D1 operating point |
| Volume flow rate | 45.6 m3/h | D1 operating point |
| Mean axial velocity | 1.79997 m/s | D4 annulus calculation |
| Static pressure rise | 14.9061 Pa | D1 operating point |

D1 supplies the fan operating point and fluid assumptions ([D1 notebook](../1.%20Design/D1_fundamentals_and_dimensional_analysis.ipynb)). D2 applies the mean-line and cascade analysis at the RMS radius ([D2 notebook](../1.%20Design/D2_mean_line_analysis_and_2d_cascade.ipynb)). D3 calculates radial blade geometry, including the RMS chord ([D3 notebook](../1.%20Design/D3_radial_equilibrium_equation.ipynb)). D4 supplies the corrected RMS airfoil geometry and aerodynamic operating point used here ([D4 notebook](../1.%20Design/D4_blade_and_rotor_design.ipynb)). The isolated-profile methodology follows the [C2 boundary-layer and GCI notebook](../../AdvancedFluidDynamicDesign-AxialFan/2_CFD/C2_boundary_layer_and_GCI.ipynb).

## RMS profile geometry

The modeled section is the **NACA 65-series RMS section** in the D4 export [17_RMS.csv](../1.%20Design/Noctua_Export/XYc/17_RMS.csv). This is the corrected, cambered RMS profile, not the unmodified symmetric reference profile.

| Geometry or design quantity | RMS value |
|---|---:|
| Chord, \(c\) | 11.8756919 mm |
| Relative thickness | 10% |
| Maximum nominal thickness | 1.187569 mm |
| Relative camber | 5.073064% |
| Maximum camber | 0.602461 mm |
| Stagger angle, \(\xi\) | 70.951065 deg |

The CSV coordinates are normalized. The profile was imported using a target chord of 11.8757 mm, then used to create the solid profile for the CFD domain. The 28 mm blade span is the extruded dimension if the finite-span solid representation is used.

## RMS operating point and velocity

D2-D4 provide the RMS velocity triangle and corrected aerodynamic design point:

| RMS flow quantity | Value |
|---|---:|
| Blade speed, \(U\) | 8.875887 m/s |
| Axial velocity, \(c_x\) | 1.824104 m/s |
| Mean relative velocity, \(W_m\) | 8.297266 m/s |
| Inlet relative angle, \(\beta_1\) | 78.386706 deg |
| Outlet relative angle, \(\beta_2\) | 75.993703 deg |
| Mean relative angle, \(\beta_m\) | 77.300127 deg |
| Corrected incidence, \(\alpha_d\) | 6.349062 deg |

The mean relative velocity was calculated using the mean velocity triangle:

\[
W_m=
\sqrt{c_x^2+
\left(U-\frac{c_{\theta2}}{2}\right)^2}
=8.297266\ \mathrm{m/s}.
\]

D4 sets the incidence from the mean relative flow angle and stagger:

\[
\alpha_d=\beta_m-\xi
=77.300127^\circ-70.951065^\circ
=6.349062^\circ.
\]

In the C2 convention, the airfoil chord remains aligned with the \(x\)-axis and the freestream direction is changed to represent incidence. The velocity components are:

\[
U_x=W_m\cos(\alpha_d)=8.24638\ \mathrm{m/s},
\qquad
U_y=W_m\sin(\alpha_d)=0.91756\ \mathrm{m/s}.
\]

The sign of \(U_y\) follows the positive-incidence convention of the imported profile. The corresponding D4 mean-flow velocity components differ slightly from this chord-relative decomposition because they use the axial/tangential rotor reference frame.

## Fluid properties and Reynolds number

| Air property | Value | Origin |
|---|---:|---|
| Density, \(\rho\) | 1.20 kg/m3 | D1/D4 assumed air properties |
| Dynamic viscosity, \(\mu\) | \(1.81\times10^{-5}\) Pa s | D1/D4 assumed air properties |
| Kinematic viscosity, \(\nu=\mu/\rho\) | \(1.50833\times10^{-5}\) m2/s | Calculated |

The RMS chord Reynolds number is:

\[
Re_c=\frac{W_m c}{\nu}
=\frac{8.297266(0.0118756919)}
{1.50833\times10^{-5}}
=6532.76.
\]

The low Reynolds number is important to interpreting the result. Transition and separation are more influential here than in the C2 tutorial's example at approximately \(5.89\times10^5\). D4's aerodynamic estimates are comparison values rather than exact CFD targets.

## Boundary-layer sizing from the C2 method

C2 estimates skin friction using the turbulent flat-plate correlation:

\[
C_f\approx0.058Re_c^{-0.2}.
\]

For the Noctua RMS section:

\[
C_f=0.0100094.
\]

The correlation gives a skin-friction coefficient, not a dimensional shear stress. The dimensional wall shear estimate is therefore:

\[
\tau_w=C_f\left(\frac{1}{2}\rho W_m^2\right)
=0.41346\ \mathrm{Pa},
\]

\[
u_\tau=\sqrt{\frac{\tau_w}{\rho}}
=0.58698\ \mathrm{m/s}.
\]

Using C2's relation \(y=y^+\nu/u_\tau\), \(y\) is the distance from the wall to the first cell center:

| Target \(y^+\) | First-cell center distance, \(y\) | Approximate first-cell height, \(2y\) |
|---:|---:|---:|
| 1 | 0.02570 mm | 0.05139 mm |
| 5 | 0.12848 mm | 0.25696 mm |
| 30 | 0.77089 mm | 1.54179 mm |

C2 recommends \(y^+\gtrsim30\) when wall functions are used. At the Noctua RMS chord, that target gives a first cell about 1.54 mm high, approximately 13% of the chord. This is too coarse to resolve the low-Reynolds-number near-wall gradients and separation behavior that this profile study is intended to examine.

Accordingly, the primary mesh target is **wall-resolved \(y^+\approx1\)**, using the C2 equation to determine the first-cell size. The estimated first-cell thickness is 0.0514 mm. This is a starting estimate from a turbulent flat-plate correlation; the actual \(y^+\) field must be checked after the run. The correlation's accuracy is limited at this low Reynolds number.

## Boundary-layer inflation parameters

The initial inflation design is:

| Parameter | Initial value | Rationale |
|---|---:|---|
| Number of layers | 10 | Resolves the wall-normal gradient across the estimated boundary layer |
| Expansion ratio | 1.2 | Gradual cell growth away from the profile |
| Near-wall first-cell thickness | 0.0514 mm | Gives estimated \(y^+\approx1\) |
| Total inflation thickness | 1.334 mm | Sum of 10 layers growing by 1.2 from 0.0514 mm |
| Minimum total thickness threshold | 1.0 mm (\(0.001\) m) | Below the estimated total inflation thickness; layers are omitted wherever their overall thickness falls below this threshold |

For ten layers with expansion ratio \(r=1.2\), the total layer stack is:

\[
\Delta_\mathrm{total}
=\Delta_1\frac{r^{10}-1}{r-1}
=0.05139\frac{1.2^{10}-1}{0.2}
=1.334\ \mathrm{mm}.
\]

The inflation control shown in the C2 setup is `Final layer thickness`: it sets the layer farthest from the wall. The tooltip confirms that, when relative layer sizing is enabled, this thickness is a fraction of the undistorted internal cell size next to the boundary layer. For 10 layers with expansion ratio 1.2, the outermost layer should be:

\[
\Delta_{10}=\Delta_1r^{10-1}
=0.05139(1.2)^9
=0.26518\ \mathrm{mm}.
\]

With relative sizing enabled, enter:

\[
f_\mathrm{final}=
\frac{0.26518\ \mathrm{mm}}{\Delta_\mathrm{adjacent\ cell}}.
\]

Thus, `0.8` is appropriate only where the adjacent internal cell is approximately 0.3315 mm. The `Min thickness` value is a cutoff for the overall added-layer stack, not a requested stack thickness: if the local stack is thinner than the cutoff, no layers are added there. The proposed 1 mm cutoff is below the estimated 1.334 mm stack, but actual layer coverage should be checked after generation. If the interface uses metres, 1 mm is `0.001 m`; an absolute final-layer thickness of 0.26518 mm is `0.00026518 m`. Verify the generated first-cell height and resulting \(y^+\).

The C2 example's wall-function target \(y^+\ge30\) is documented above for comparison, but is not the selected Noctua boundary-layer target.

## Computational domain and boundaries

The external-flow domain followed the C2 proportions, scaled using the Noctua chord:

| Direction | Extent | Distance |
|---|---:|---:|
| Upstream | \(5c\) | 59.38 mm |
| Downstream | \(15c\) | 178.14 mm |
| Above and below | \(5c\) each | 59.38 mm each |
| Extruded span, if 3D | — | 28 mm |

The RMS profile was isolated in an external fluid domain. The airfoil was a no-slip wall. As in C2, a custom freestream condition was assigned to the external boundaries in the chordwise and normal directions. Symmetry was assigned to the front and back faces for the 2D extruded approximation. The initial pressure was 0 Pa.

## Mesh refinement

The C2 hex-dominant parametric approach was adopted:

- Background mesh box around the external domain.
- Level-4 region refinement around the profile and wake.
- Level-5 surface refinement on the profile.
- Ten-layer inflation on the airfoil with expansion ratio 1.2.
- Fine near-wall cells sized for an estimated \(y^+\approx1\).

The original C2 physical box dimensions were not retained; domain lengths and refinement regions were scaled using the Noctua RMS chord.

## Generated medium mesh: initial quality check

The medium mesh was generated and passed the platform's mesh check. The OpenFOAM 2606 log also completed reconstruction of the mesh from two processor partitions. The reported mesh size and cell types were:

| Mesh statistic | Reported value |
|---|---:|
| Nodes | 1,362,020 |
| Faces | 3,877,714 |
| Volume cells | 1,258,478 |
| Hexahedra | 1,245,656 |
| Prisms | 928 |
| Polyhedra | 11,894 |
| Tetrahedra / pyramids | 0 / 0 |

The reported non-orthogonality ranged from 0 to 77.29°, with a mean of 3.10° and a 99.99th percentile of 76.53°. The maximum remained below the stated acceptance limit of 88°, and the platform reported that the mesh met its quality criteria. The high-end tail is concentrated near that limit and should be considered if solver convergence is poor.

Visual inspection showed inflation following both airfoil surfaces and refinement around the profile and downstream wake. Some cells were visibly distorted near the leading and trailing edges, but no obvious gap or failed inflation region was apparent in the supplied views. The mesh contains about 1.26 million volume cells, so its computational cost is substantial for an initial medium case.

This mesh check does not establish the realized first-cell height or \(y^+\). Those values require inspecting the generated near-wall cells and, for actual \(y^+\), running the flow solution. The medium mesh remains the initial grid for the solver and later grid-convergence comparison.

## Medium-mesh forces and aerodynamic coefficients

The medium-run force history is in [Forces_C2_medium.csv](./Data/Forces_C2_medium.csv). Its total-force columns were processed with `get_forces_from_csv` and `LiftDragCoefficients` from the C2 [`utils.py`](../../AdvancedFluidDynamicDesign-AxialFan/2_CFD/resources/utils.py), following the workflow in the [C2 notebook](../../AdvancedFluidDynamicDesign-AxialFan/2_CFD/C2_boundary_layer_and_GCI.ipynb).

### Averaging the force history

The C2 function reads the last 200 records to leave out the initial part of the force history. For this file, that is the data with time values from 801 to 1000. For each force component, it calculates the arithmetic mean and twice the sample standard deviation:

\[
F_x=\overline{\texttt{TOTAL\_FORCE\_X}},\qquad
F_y=\overline{\texttt{TOTAL\_FORCE\_Y}},
\]
\[
F_{x,\mathrm{err}}=2s_x,\qquad
F_{y,\mathrm{err}}=2s_y.
\]

The resulting mean forces and the helper-reported spreads are:

| Quantity | Medium-mesh result |
|---|---:|
| \(F_x\) | \(0.000455017\ \mathrm{N}\) |
| \(F_y\) | \(0.006805152\ \mathrm{N}\) |
| \(F_{x,\mathrm{err}}\) | \(0.000007067\ \mathrm{N}\) |
| \(F_{y,\mathrm{err}}\) | \(0.000447351\ \mathrm{N}\) |
| Resultant force magnitude, \(\sqrt{F_x^2+F_y^2}\) | \(0.006820347\ \mathrm{N}\) |

The helper multiplies the standard deviations of the force samples by two; this reports the spread of the force history, not the standard error of its mean. The reported spreads therefore describe variation within the selected records and are not formal confidence intervals for the mean.

As a check on the averaging window, the mean coefficients from records 601–800 are \(C_L=0.489821\) and \(C_D=0.087822\); for records 801–1000 they are \(C_L=0.488748\) and \(C_D=0.087714\). The respective changes are about 0.22% and 0.12%, so the late-window mean forces are stable across these two adjacent intervals, despite variation within the intervals.

### Resolving lift and drag

The helper rotates the force components into the chord-relative lift and drag directions using \(\alpha=6.349062^\circ\):

\[
L=F_y\cos\alpha-F_x\sin\alpha,\qquad
D=F_x\cos\alpha+F_y\sin\alpha.
\]

For these inputs, \(\cos\alpha=0.9938666\) and \(\sin\alpha=0.1105854\), giving:

\[
L=(0.006805152)(0.9938666)
 -(0.000455017)(0.1105854)
=0.006713095\ \mathrm{N},
\]
\[
D=(0.000455017)(0.9938666)
 +(0.006805152)(0.1105854)
=0.001204776\ \mathrm{N}.
\]

The helper propagates the component spreads using the relative-force ratios:

\[
L_{\mathrm{err}}=|L|\sqrt{
\left(\frac{F_{x,\mathrm{err}}}{F_x}\right)^2+
\left(\frac{F_{y,\mathrm{err}}}{F_y}\right)^2},
\quad
D_{\mathrm{err}}=|D|\sqrt{
\left(\frac{F_{x,\mathrm{err}}}{F_x}\right)^2+
\left(\frac{F_{y,\mathrm{err}}}{F_y}\right)^2}.
\]

This gives \(L_{\mathrm{err}}=0.000453451\ \mathrm{N}\) and \(D_{\mathrm{err}}=0.000081379\ \mathrm{N}\). These are the C2 helper's propagated spread estimates.

### Lift and drag coefficients

The coefficient calculation uses the RMS operating and geometry values \(U=8.297266\ \mathrm{m/s}\), \(\rho=1.20\ \mathrm{kg/m^3}\), \(c=0.0118756919\ \mathrm{m}\), \(b=0.028\ \mathrm{m}\), and \(\alpha=6.349062^\circ\). The reference area and dynamic pressure are:

\[
A=cb=0.0003325193732\ \mathrm{m^2},\qquad
q=\frac12\rho U^2=41.30677\ \mathrm{Pa},
\]
\[
qA=\frac12\rho U^2cb=0.01373530\ \mathrm{N}.
\]

The helper calculates \(C_L=L/(qA)\) and \(C_D=D/(qA)\), and scales the lift and drag spreads by the same denominator:

| Result | Medium-mesh value |
|---|---:|
| Lift, \(L\) | \(0.006713095\ \mathrm{N}\) |
| Drag, \(D\) | \(0.001204776\ \mathrm{N}\) |
| \(C_L\) | \(0.488748 \pm 0.033014\) |
| \(C_D\) | \(0.087714 \pm 0.005925\) |
| \(C_L/C_D=L/D\) | \(5.57207\) |

Compared with D4's design estimates (\(C_L=0.550774\), \(C_D=0.087433\)), the medium-mesh drag coefficient is about 0.32% higher, while lift is about 11.3% lower. The resulting lift-to-drag ratio is about 11.5% lower than D4's value of 6.29939. These differences are for interpretation, not acceptance thresholds: D4's values are design-model estimates, and the coefficient spreads shown here come from force variation, not mesh-discretization uncertainty. The late-window force averages are stable across adjacent intervals, but the residual behavior and model limitations still need to be considered when judging solution convergence.

## Coarse-mesh forces and coefficients

The coarse-run data are in [Forces_C2_coarse.csv](./Data/Forces_C2_coarse.csv). The same C2 helper functions, inputs and last-200-record averaging method used for the medium mesh were applied. This file contains 1000 records, so the averaging window is records 801–1000.

| Quantity | Coarse-mesh result |
|---|---:|
| \(F_x\) | \(0.000432613\ \mathrm{N}\) |
| \(F_y\) | \(0.007326587\ \mathrm{N}\) |
| \(F_{x,\mathrm{err}}=2s_x\) | \(0.000001363\ \mathrm{N}\) |
| \(F_{y,\mathrm{err}}=2s_y\) | \(0.000038728\ \mathrm{N}\) |
| Resultant force magnitude, \(\sqrt{F_x^2+F_y^2}\) | \(0.007339348\ \mathrm{N}\) |

Using the same \(\alpha=6.349062^\circ\) force rotation:

\[
L=F_y\cos\alpha-F_x\sin\alpha
=0.007233810\ \mathrm{N},\qquad
D=F_x\cos\alpha+F_y\sin\alpha
=0.001240173\ \mathrm{N}.
\]

The helper's propagated force spreads are \(L_{\mathrm{err}}=0.000044514\ \mathrm{N}\) and \(D_{\mathrm{err}}=0.000007632\ \mathrm{N}\). With the same \(qA=0.01373530\ \mathrm{N}\):

| Result | Coarse-mesh value |
|---|---:|
| \(C_L\) | \(0.526658 \pm 0.003241\) |
| \(C_D\) | \(0.090291 \pm 0.000556\) |
| \(C_L/C_D=L/D\) | \(5.83290\) |

The consecutive 200-record windows (601–800 and 801–1000) give \(C_L=0.527399\) and \(0.526658\), respectively, and \(C_D=0.090335\) and \(0.090291\). The changes are about 0.14% for lift and 0.05% for drag.

## Fine-mesh forces and coefficients

The fine-run force history is in [Forces_C2_fine.csv](./Data/Forces_C2_fine.csv). The same C2 helper functions and last-200-record averaging method were used; this file also contains 1000 records, so the averaged window is records 801–1000.

| Quantity | Fine-mesh result |
|---|---:|
| \(F_x\) | \(0.000554452\ \mathrm{N}\) |
| \(F_y\) | \(0.006667606\ \mathrm{N}\) |
| \(F_{x,\mathrm{err}}=2s_x\) | \(0.000009972\ \mathrm{N}\) |
| \(F_{y,\mathrm{err}}=2s_y\) | \(0.000682720\ \mathrm{N}\) |
| Resultant force magnitude, \(\sqrt{F_x^2+F_y^2}\) | \(0.006690619\ \mathrm{N}\) |

Using the same \(\alpha=6.349062^\circ\) force rotation:

\[
L=F_y\cos\alpha-F_x\sin\alpha
=0.006565396\ \mathrm{N},\qquad
D=F_x\cos\alpha+F_y\sin\alpha
=0.001288391\ \mathrm{N}.
\]

The helper's propagated force spreads are \(L_{\mathrm{err}}=0.000682546\ \mathrm{N}\) and \(D_{\mathrm{err}}=0.000133943\ \mathrm{N}\). With the same \(qA=0.01373530\ \mathrm{N}\):

| Result | Fine-mesh value |
|---|---:|
| \(C_L\) | \(0.477994 \pm 0.049693\) |
| \(C_D\) | \(0.093801 \pm 0.009752\) |
| \(C_L/C_D=L/D\) | \(5.09581\) |

The 601–800 and 801–1000 windows give \(C_L=0.482050\) and \(0.477994\), and \(C_D=0.094338\) and \(0.093801\), respectively. The late-window means differ by about 0.84% for lift and 0.57% for drag.

## Results across the three grids

| Mesh | \(h\) | \(C_L\) | \(C_D\) | \(C_L/C_D\) |
|---|---:|---:|---:|---:|
| Coarse | 1.411227 | 0.526658 | 0.090291 | 5.83290 |
| Medium | 1.000000 | 0.488748 | 0.087714 | 5.57207 |
| Fine | 0.723299 | 0.477994 | 0.093801 | 5.09581 |

Lift decreases monotonically as the mesh is refined. Drag is non-monotonic: it decreases from coarse to medium, then increases on the fine mesh. This behavior is assessed further by the separate C2 GCI calculations below.

## Simulation outputs and comparison values

The force monitor was assigned to the RMS airfoil surface. Lift and drag coefficients used the RMS chord and the freestream relative velocity \(W_m=8.297266\) m/s.

For a 2D unit-span calculation, the reference area is:

\[
A=c(1\ \mathrm{m})=0.01187569\ \mathrm{m^2}.
\]

For the 28 mm extruded profile:

\[
A=cb=0.0118756919(0.028)
=3.32519\times10^{-4}\ \mathrm{m^2}.
\]

D4's drag-corrected RMS results are the design-model comparison values:

| Quantity | D4 value |
|---|---:|
| \(C_L\) | 0.550774 |
| \(C_D\) | 0.087433 |
| \(C_L/C_D\) | 6.29939 |
| Analysis confidence | 0.98699 |

The CFD results are interpreted alongside these values, not required to match them exactly. The D4 values are generated by a 2D NeuralFoil-based design process and do not include all CFD modeling, transition or mesh effects.

## Mesh convergence

The three C2 mesh resolutions were retained for the grid-convergence study:

| Mesh | Bounding-box resolution |
|---|---:|
| Coarse | 56 x 28 |
| Medium | 80 x 40 |
| Fine | 112 x 56 |

The airfoil, flow properties, velocity, incidence, boundary conditions and wall-normal sizing were held fixed. The recorded quantities were \(C_L\), \(C_D\), force convergence, residual convergence, cell/face counts and the wall \(y^+\) distribution.

Following C2, relative grid sizes are obtained from the number \(N\) of two-dimensional cells, counted from faces on a spanwise symmetry boundary in each mesh log. The three-dimensional volume-cell counts are not used for this 2D grid-size estimate:

\[
h_c=\sqrt{\frac{N_m}{N_c}},\qquad h_m=1,\qquad
h_f=\sqrt{\frac{N_m}{N_f}}.
\]

The mesh-log counts taken from one spanwise symmetry patch (`ZMin_fluidRegion_External`) and the resulting relative grid sizes are:

| Mesh | \(N\), faces on one spanwise symmetry plane | Relative grid size, \(h\) |
|---|---:|---:|
| Coarse | 40,058 | 1.411227 |
| Medium | 79,778 | 1.000000 |
| Fine | 152,492 | 0.723299 |

The matching `ZMax_fluidRegion_External` counts were not added a second time. The refinement ratios are \(r_{21}=h_m/h_f=1.382554\) and \(r_{32}=h_c/h_m=1.411227\). For each coefficient \(\phi\), the C2 procedure uses the three-grid differences \(\epsilon_{21}=\phi_m-\phi_f\) and \(\epsilon_{32}=\phi_c-\phi_m\), then iterates the apparent order \(p\) with relaxation factor 0.5 and tolerance \(10^{-4}\). With \(s=\operatorname{sign}(\epsilon_{32}/\epsilon_{21})\), the iteration is:

\[
p^{(k+1)}=\frac{1}{2}p^{(k)}
+\frac{1}{2\ln r_{21}}\left|
\ln\left|\frac{\epsilon_{32}}{\epsilon_{21}}\right|
+\ln\left(\frac{r_{21}^{p^{(k)}}-s}{r_{32}^{p^{(k)}}-s}\right)
\right|.
\]

For each adjacent grid pair, the C2 Richardson estimate and relative errors are:

\[
\phi_{\mathrm{ext},21}=
\frac{r_{21}^{p}\phi_f-\phi_m}{r_{21}^{p}-1},\quad
e_{\mathrm{approx},21}=\left|\frac{\phi_f-\phi_m}{\phi_f}\right|,\quad
e_{\mathrm{extrap},21}=
\left|\frac{\phi_{\mathrm{ext},21}-\phi_f}{\phi_{\mathrm{ext},21}}\right|,
\]

\[
\mathrm{GCI}_{\mathrm{fine},21}=
\frac{1.25e_{\mathrm{approx},21}}{r_{21}^{p}-1},\qquad
\mathrm{GCI}_{\mathrm{coarse},21}=
r_{21}^{p}\mathrm{GCI}_{\mathrm{fine},21}.
\]

The medium/coarse pair uses the analogous expressions with \(r_{32}\), \(\phi_m\) and \(\phi_c\). GCI values below are relative fractions expressed as percentages; they are grid-discretization estimates, not the force-history spreads reported with each coefficient.

| Quantity | \(p\) | \(\phi_{\mathrm{ext},21}\) | \(e_{\mathrm{approx},21}\) | \(e_{\mathrm{extrap},21}\) | Fine GCI, 21 | Coarse GCI, 21 |
|---|---:|---:|---:|---:|---:|---:|
| \(C_L\) | 3.5653 | 0.473047 | 2.2497% | 1.0458% | 1.2937% | 4.1057% |
| \(C_D\) | 2.7798 | 0.097969 | 6.4898% | 4.2537% | 5.5534% | 13.6657% |

| Quantity | \(\phi_{\mathrm{ext},32}\) | \(e_{\mathrm{approx},32}\) | \(e_{\mathrm{extrap},32}\) | Fine GCI, 32 | Coarse GCI, 32 |
|---|---:|---:|---:|---:|---:|
| \(C_L\) | 0.473048 | 7.7567% | 3.3189% | 4.0153% | 13.7112% |
| \(C_D\) | 0.086108 | 2.9380% | 1.8643% | 2.2878% | 5.9603% |

The C2 asymptotic ratios are 1.0225 for \(C_L\) and 5.9733 for \(C_D\). The lift ratio is close to unity, indicating that the lift sequence is near the asymptotic range for this test. The drag ratio is far from unity; together with the non-monotonic drag sequence and the different extrapolations from the fine/medium and medium/coarse pairs (0.097969 and 0.086108), this means the drag GCI/extrapolation is not a reliable mesh-independent estimate.

The C2 GCI calculation assumes that the force-derived coefficients are sufficiently converged scalar values. The reported helper spreads are \(0.0330\) and \(0.0497\) for medium and fine \(C_L\), respectively, while the medium-to-fine mean change is only about \(0.0108\). For \(C_D\), the corresponding spreads are \(0.0059\) and \(0.0098\), compared with a medium-to-fine change of about \(0.0061\). These spreads are twice the sample standard deviations over the averaging window, not standard errors of the mean, and are not included in the GCI. Thus the lift GCI is a useful discretization indicator but should be interpreted alongside force/residual convergence; the drag GCI is especially inconclusive.

The physical near-wall first-cell height should also be checked across all three meshes; keeping the same relative `Final layer thickness` value does not necessarily keep that physical height fixed.

### Three-grid coefficient-versus-grid plots and design reference

The plots follow the C2 convention, with the coefficient on the vertical axis and relative grid size \(h\) on the horizontal axis. They show all three CFD results, the fine/medium Richardson extrapolation, and the corrected RMS design estimate from the [D4 notebook](../1.%20Design/D4_blade_and_rotor_design.ipynb). The design line is a comparison reference, not a CFD acceptance target. The drag plot's extrapolation does not represent the coarse-grid point well, consistent with its non-monotonic sequence and non-asymptotic ratio.

| Quantity | D4 design reference | Coarse CFD (difference) | Medium CFD (difference) | Fine CFD (difference) |
|---|---:|---:|---:|---:|
| \(C_L\) | 0.550774 | 0.526658 (-4.38%) | 0.488748 (-11.26%) | 0.477994 (-13.21%) |
| \(C_D\) | 0.087433 | 0.090291 (+3.27%) | 0.087714 (+0.32%) | 0.093801 (+7.28%) |
| \(C_L/C_D\) | 6.29939 | 5.83290 (-7.41%) | 5.57207 (-11.55%) | 5.09581 (-19.11%) |

![Three-grid lift coefficient convergence plot](./Data/GCI_Lift_ThreeGrid.png)

![Three-grid drag coefficient convergence plot](./Data/GCI_Drag_ThreeGrid.png)

## Interpretation limits

This setup represents one RMS section at one design operating point. The low Reynolds number and turbulent flat-plate skin-friction estimate introduce uncertainty in transition and wall shear. The computed \(y^+\), force convergence and mesh convergence are therefore essential checks. Conclusions about the complete fan require subsequent cascade and three-dimensional rotor simulations.
