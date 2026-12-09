# F1 car external-flow CFD study

A portfolio snapshot of an incompressible external aerodynamics simulation of an F1-style car, run in SimScale. The repository contains selected visual outputs and the small solver-setup dictionaries. It is intended to document the study, not to reproduce the complete run locally.

## Results gallery

| View | Image |
| --- | --- |
| Velocity streamlines, side view | ![Streamlines around the car, side view](images/streamlines-side-view.png) |
| Velocity streamlines, perspective | ![Streamlines around the car, perspective](images/streamlines-perspective.png) |
| Surface contour view | ![Surface contours on the car](images/surface-contours.png) |
| Force coefficients | ![Force coefficient history](images/force-coefficients.png) |
| Solver residual history | ![Solver residual history](images/residual-history.png) |
| Force history | ![Force history](images/force-history.png) |

## Simulation setup

- Solver: SimScale `simscaleSimpleFoam`, steady-state incompressible flow.
- Turbulence: RANS, `kOmegaSST`.
- Kinematic viscosity: `1.5295e-05 m^2/s`.
- Reference density: `1.1965 kg/m^3`.
- Reference freestream speed in the force-coefficient setup: `100 m/s`.
- Force coefficient references: `Aref = 0.699741 m^2`, `lRef = 5.245 m`.
- Saved solution checkpoints: 0 through 1000, every 100 solver steps.

The run log reported successful preparation, preprocessing, and completion. It also warned that five small faces were defeatured because the mesh was too coarse: `face 9`, `face 14192`, `face 14112`, `face 642`, and `face 14156`.

## Interpretation and limitations

Treat the reported forces and coefficients as preliminary. The saved coefficient history changes during the run, including toward the last checkpoints, so convergence of the aerodynamic quantities has not been demonstrated. The residual plot also shows some residuals remaining above the configured residual-control targets. The steady-state solver's output index is not elapsed physical time; chart axes labelled “Time (s)” should be interpreted as solver progression for this case.

The images are SimScale post-processing screenshots. They are useful for visual communication, but should be accompanied by the mesh warning and convergence caveat when presenting numerical results.

## Repository contents

- `images/`: selected post-processing screenshots and history plots.
- `case-setup/`: copied solver and material dictionaries for reference.
- Full mesh, geometry, and field results are not included. The source case is approximately 25 GB and the mesh/geometry source files were not present in the inspected export. Use the original SimScale project/run for those assets and for full reproduction.

## Reproduction

This repository alone is not a runnable OpenFOAM case. The solver name and configured libraries are SimScale-specific, and the complete mesh and field data are omitted. To reproduce the result, use the original SimScale project and simulation setup, including the original geometry, mesh, boundary assignments, and run configuration.
