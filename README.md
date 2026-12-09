# F1 car external-flow CFD study

A portfolio snapshot of an incompressible external aerodynamics simulation of an F1-style car, run in SimScale.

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

## Methodology

1. Prepared the F1-style car and surrounding flow region in SimScale, then generated the computational mesh and applied the flow boundary conditions.
2. Set up a steady-state, incompressible simulation with the `simscaleSimpleFoam` solver and the RANS `kOmegaSST` turbulence model. The setup used air properties of `1.1965 kg/m^3` density and `1.5295e-05 m^2/s` kinematic viscosity, with a `100 m/s` freestream reference speed.
3. Ran the simulation to 1000 solver iterations, saving checkpoints every 100 iterations. The force calculations used a reference area of `0.699741 m^2` and reference length of `5.245 m`.
4. Examined velocity streamlines and surface pressure contours, then reviewed the aerodynamic force and coefficient histories alongside the solver residuals.

At the final saved checkpoint, the reported coefficients were approximately `Cd = 0.678`, `Cl = -0.289`, and `Cs = -0.492`. These are preliminary values because the coefficient history was still changing near the end of the run.

## Interpretation and limitations

Treat the reported forces and coefficients as preliminary. The saved coefficient history changes during the run, including toward the last checkpoints, so convergence of the aerodynamic quantities has not been demonstrated. The residual plot also shows some residuals remaining above the configured residual-control targets. The steady-state solver's output index is not elapsed physical time; chart axes labelled “Time (s)” should be interpreted as solver progression for this case.

The images are SimScale post-processing screenshots. They are useful for visual communication, but should be accompanied by the mesh warning and convergence caveat when presenting numerical results.

## Repository contents

- `images/`: selected post-processing screenshots and history plots.
- `case-setup/`: solver, numerical scheme, solution, and material dictionaries used for the study.
