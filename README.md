# GT Car Spoiler: CFD Simulation Analysis

CFD study of external airflow over a GT car rear spoiler, analyzing the pressure and velocity fields responsible for aerodynamic down-force generation.

**Author:** Umair · B.E. Mechanical Engineering, National University of Sciences and Technology (NUST), Karachi

**Tools:** SimScale (cloud CFD, OpenFOAM backend) · simpleFoam solver · k-omega SST turbulence model

---

## Overview

A rear spoiler generates down-force by creating a pressure difference between its upper and lower surfaces: higher pressure below, lower pressure above which is pushing the car into the road and improving tyre grip and cornering. This project simulates that pressure and velocity field on a multi-element GT wing (with end plates and mounting struts) at two freestream speeds, and checks whether the flow behavior scales predictably with velocity.

## Geometry

![GT Car Spoiler geometry, isometric view](fig01_geometry_isometric.png)
*Multi-element rear wing with end plates and mounting struts. Full CAD model: [`cad/geometry.SLDPRT`](cad/geometry.SLDPRT)*

## Simulation Setup

| Parameter | Value |
|---|---|
| Solver | simpleFoam (steady-state, incompressible RANS) |
| Turbulence model | k-omega SST, automatic wall treatment |
| Freestream velocities | 10 m/s and 25 m/s |
| Outlet pressure | 0 Pa (gauge) |
| Iterations | 1000 |
| Mesh | Hex-dominant, automatic boundary layer inflation, 2.1M cells / 2.3M nodes |
| Domain | Half-domain with symmetry plane (halves cell count) |

Six boundary conditions were defined: no-slip wall on the spoiler surface, slip walls on the outer domain, a fixed-velocity inlet, a pressure outlet, a moving ground plane (matching inlet speed to replicate ground effect), and a symmetry plane.

![Hex-dominant mesh of the fluid domain](fig02_mesh_hexdominant.png)
*Hex-dominant mesh, 2.1M cells, with refined cell distribution around the spoiler.*

## Results at 10 m/s

**Convergence**

![Solver residuals vs iterations, 10 m/s](fig03_residuals_10ms.png)
*All residuals decrease monotonically. Velocity/k converge to ~3×10⁻⁴, omega to ~3×10⁻⁶, pressure levels off near 1×10⁻².*

**Pressure Distribution**

Surface pressure range: **-210.2 Pa to +65.77 Pa**

![Surface pressure, isometric view, 10 m/s](fig04_pressure_isometric_10ms.png)
*Highest pressure at the leading edge stagnation point; lowest at the struts and trailing underside.*

![Surface pressure, side view, 10 m/s](fig05_pressure_side_10ms.png)
*Pressure gradient along the chord.*

**Velocity and Streamlines**

![Streamlines colored by velocity magnitude, 10 m/s](fig06_streamlines_10ms.png)
*Freestream 10 m/s, accelerating to a peak of 18.42 m/s over the upper surface and no flow separation observed.*

![Side view, streamlines and pressure, 10 m/s](fig07_streamlines_pressure_side_10ms.png)
*Combined streamline and pressure view showing attached flow along the full chord.*

## Results at 25 m/s

A second run at 25 m/s freestream (same mesh, boundary conditions, and turbulence model) checked whether the spoiler's behavior simply scales with speed.

Surface pressure range: **-1348 Pa to +416 Pa** · Peak flow velocity: **46.06 m/s**

![Pressure distribution, 25 m/s](fig08_pressure_25ms.png)
*Same overall pattern as the 10 m/s case, scaled up.*

![Streamlines, 25 m/s](fig09_streamlines_25ms.png)
*Flow accelerates smoothly over the curved surface with no separation, matching the 10 m/s behavior.*

![Residual convergence, 25 m/s](fig10_residuals_25ms.png)
*Velocity/k settle around 3×10⁻³, pressure around 1×10⁻², omega drops to ~1×10⁻⁵.*

![Side view, streamlines and pressure, 25 m/s](fig11_streamlines_side_25ms.png)
*Flow stays attached along the full upper surface length at this speed too.*

## Scaling Comparison

Dynamic pressure scales with velocity squared, so the 25 m/s results were checked against a U² prediction from the 10 m/s baseline:

| | 10 m/s | 25 m/s | U² Prediction |
|---|---|---|---|
| Peak surface pressure | +65.77 Pa | +416 Pa | +411 Pa (1.2% diff) |
| Min surface pressure | -210.2 Pa | -1348 Pa | -1314 Pa (2.6% diff) |
| Peak/freestream velocity ratio | 1.842 | 1.842 | - |
| Flow separation | None | None | - |

The close match confirms the flow topology doesn't change between speeds and it just scales with velocity, as expected.

## Key Results

| | |
|---|---|
| Freestream velocity | 10 m/s |
| Peak surface pressure | +65.77 Pa (leading edge stagnation) |
| Minimum pressure | -210.2 Pa (struts and trailing underside) |
| Peak flow velocity | 18.42 m/s over upper surface (+84% above freestream) |
| Flow separation | None observed at 10 m/s |
| Convergence | All residuals stable and decreasing at 1000 iterations |

## Repository Contents

```
├── README.md
├── report/
│   └── CFD_Report_Spoiler_UmairAmir.docx
├── cad/
│   └── geometry.SLDPRT
├── data/
│   ├── run_10ms_residuals.csv
│   └── run_25ms_residuals.csv
└── images/
    ├── fig01_geometry_isometric.png
    ├── fig02_mesh_hexdominant.png
    ├── fig03_residuals_10ms.png
    ├── fig04_pressure_isometric_10ms.png
    ├── fig05_pressure_side_10ms.png
    ├── fig06_streamlines_10ms.png
    ├── fig07_streamlines_pressure_side_10ms.png
    ├── fig08_pressure_25ms.png
    ├── fig09_streamlines_25ms.png
    ├── fig10_residuals_25ms.png
    └── fig11_streamlines_side_25ms.png
```

Full write-up with detailed mesh statistics and boundary condition breakdowns: [`report/CFD_Report_Spoiler_UmairAmir.docx`](report/CFD_Report_Spoiler_UmairAmir.docx)

## Skills Demonstrated

SimScale · OpenFOAM (simpleFoam) · k-omega SST turbulence modeling · hex-dominant meshing · boundary condition setup · residual convergence monitoring · pressure/velocity post-processing · external aerodynamics analysis
