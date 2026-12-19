# AeroFlow

AeroFlow is a browser-based 2D virtual wind tunnel under development. Its first experiment asks a question about flow around a cylinder. **How can a steady inlet produce an oscillating wake, and how accurately can we measure its frequency?**

**Current status** — The React and TypeScript starter screen runs locally with Vite. Vitest is configured. The numerical solver, tests and interactive flow visualizations are planned.

## Run locally

Use Node.js 24 and npm. From the repository root, install the locked dependencies and start the development server.

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. The current screen displays the AeroFlow title. Run `npm run build` to check the production build.

## First experiment

The proposed solver uses a two-dimensional lattice Boltzmann model with nine velocity states per grid site (D2Q9) and a single relaxation time (BGK). The solver will run independently of React so the same numerical code can power both automated checks and the browser demo.

1. Verify that uniform flow stays uniform and that a decaying shear wave reproduces the specified viscosity.
2. Compare flow between parallel walls with the analytical parabolic velocity profile.
3. Measure the length of the recirculation region behind a cylinder at Reynolds number 20.
4. At Reynolds number 100, sample the transverse velocity downstream and estimate the vortex shedding frequency.

The final comparison will use the Strouhal number $St = fD/U$, where $f$ is the shedding frequency, $D$ is the cylinder diameter and $U$ is the mean inlet speed. The measurement will use simulation time so the result is independent of the display frame rate.

## Scope and evidence

The initial model targets low-speed, two-dimensional laminar flow in a confined channel. The reference cases are [Schäfer and Turek's cylinder benchmarks](https://www.mathematik.tu-dortmund.de/lsiii/cms/papers/SchaeferTurek1996.pdf), cases 2D-1 and 2D-2. Reports will include the grid spacing, boundary conditions, measurement window and error relative to the reference for each case.

## Author

Hayden Gamblin
