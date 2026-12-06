# F1 Wing Flap Modal Analysis: Aluminum 6061 vs. Carbon Fiber (CFRP)

A Finite Element Analysis (FEA) study using **PrePoMax (CalculiX)** to determine the natural frequencies and mode shapes of a simplified F1 wing flap, evaluating the stiffness-to-weight trade-off between Aluminum 6061 and Carbon Fiber.

## Problem Statement
In Formula 1 and aerospace structures, thin cantilevered wing elements experience continuous aerodynamic loads and turbulent buffeting. If airflow excitation matches a wing's natural frequency, **resonance** and **aeroelastic flutter** can occur—causing severe vibration or structural failure.

This project models a simplified wing plate to extract its fundamental vibration modes and quantify how switching to composite materials shifts natural frequencies out of the dangerous low-frequency range while reducing mass.

## Geometry & Simulation Setup
* **CAD Model:** `300 mm × 100 mm × 3 mm` rectangular cantilever plate (created in Fusion 360, exported as `.STEP`).
* **Solver:** CalculiX via PrePoMax (`mm, ton, s, °C` unit system).
* **Boundary Condition:** Fixed support applied to one `100 mm × 3 mm` root face (simulating attachment to the chassis/nose), leaving the opposite tip free.
* **Analysis Type:** Linear Frequency (Modal) Analysis extracting the first 5 natural frequencies.

![Mesh and Boundary Conditions](images_sim/Mesh_to_root_edge.png)

## Material Properties
| Property | Aluminum 6061 | Carbon Fiber (CFRP) |
| :--- | :--- | :--- |
| **Young's Modulus ($E$)** | `69,000 MPa` | `135,000 MPa` |
| **Density ($\rho$)** | `2.70e-9 ton/mm³` | `1.60e-9 ton/mm³` |
| **Poisson's Ratio ($\nu$)** | `0.33` | `0.30` |

## Results & Engineering Trade-offs

| Metric | Aluminum 6061 | Carbon Fiber (CFRP) | Change |
| :--- | :--- | :--- | :--- |
| **Total Mass** | `243 g` | `144 g` | **-40.7%** |
| **Mode 1 (1st Bending)** | `28.0 Hz` | `50.64 Hz` | **+80.9%** |
| **Mode 2** | *(Baseline)* | `310.6 Hz` | Shifted higher |

### Mode Shape Visualizations
![Aluminum Mode 1](<img width="1536" height="677" alt="Aluminium_mode1" src="https://github.com/user-attachments/assets/8147e68f-63c4-46d3-aa93-2bca3aff8751" />
)
![Carbon Fiber Mode 1](<img width="1523" height="680" alt="Carbon_fiber_mode1" src="https://github.com/user-attachments/assets/2b6291af-8a05-4b2b-81dd-d16b1236e2c5" />
)

### Key Takeaways
* **Analytical Verification:** The Aluminum Mode 1 result (`28.0 Hz`) closely matches analytical cantilever beam theory (`~27.5–28.5 Hz`), validating the mesh and fixed-root boundary condition.
* **Stiffness-to-Weight Advantage:** Because natural frequency scales with $\sqrt{E / \rho}$, switching to CFRP increased the first bending frequency by **80.9%** while cutting structural mass by **40.7%**.
* **Real-World Trade-off:** While CFRP dramatically improves flutter resistance and lap-time weight savings, it carries higher manufacturing costs and brittle failure characteristics compared to ductile aluminum.

## Assumptions & Simplifications
* **Isotropic CFRP Approximation:** Carbon fiber was modeled as an isotropic material for a clean baseline comparison. Real aerospace/F1 composites are orthotropic and depend heavily on ply orientation and layup sequence.
* **Simplified Geometry:** Modeled as a flat plate rather than a cambered airfoil to isolate fundamental bending and torsional behavior.
* **No Aerodynamic Damping:** Modal analysis evaluates free vibration in a vacuum without airflow damping or coupled fluid-structure interaction (FSI).

## How to Reproduce
1. Download and open **PrePoMax** (v3.0.0+).
2. Open `wing_modal.pmx` (or import `wing_flat.step`, generate a 3D mesh, apply the material properties above, fix one `100 mm × 3 mm` end face, and add a 5-mode Frequency step).
3. Run **Analysis → Run** and inspect Modes 1–5 in the **Results** tab.
