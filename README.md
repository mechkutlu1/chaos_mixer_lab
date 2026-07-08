# Chaotic Mixing Lab

Single-page, installable PWA companion app: 3D particle-scale simulation of binary
mixing under chaotic trajectory control.

Two mixer configurations:
- **Turbula 3D tumbler** (default) — cylindrical vessel with dual-axis inversion
  kinematics R = Rz(β)·Rx(α), β = β₀ sin 2α; primary spin rate modulated as
  α̇(t) = ω₀·x̂(t) by the chaotic drive. Simulated in the vessel body frame with
  centrifugal, Euler and Coriolis pseudo-forces plus sub-grid wall roughness.
- **Double-cone tumbler** (optional) — drum angular velocity modulated by the
  normalised first state of a chaotic system, ω(t) = ω₀·x̂(t), with a lightweight
  DEM-style granular model (gravity, wall friction/restitution, particle contacts
  via spatial hashing).
- **Magnetic stirrer** — the stir-bar vortex centre follows the chaotic set-point
  p(t) = s·(x̂, ŷ)(t), reproducing the relative beaker–bar kinematics of a
  Cartesian-gantry stirrer; tracers are advected in a Rankine-type swirl with
  secondary axial circulation.

Chaotic drives: Rössler, Chen, Thomas, Aizawa, Dadras, **Sprott-A**, **Lorenz**,
**Halvorsen** (all RK4, bounds learned by burn-in), plus a conventional
constant-speed / fixed-centre baseline.
Mixing quality: Lacey index over an Eulerian grid, updated every 0.5 s of simulated
time, with a live history plot. Viewport snapshots export as PNG for figures.

## Deploy on GitHub Pages
1. Create a repository and place these files at the **repository root**
   (keep the name `index.html`; keep `.nojekyll`).
2. Settings → Pages → Source: *Deploy from a branch* → `main` / root.
3. Open `https://<user>.github.io/<repo>/`. All paths are relative, so project
   sub-path hosting works; the service worker makes it installable and
   fully offline after first load (three.js is bundled locally in `js/`).

## Files
- `index.html` — the entire app (UI, physics, rendering)
- `js/three.min.js` — three.js r128, bundled so no CDN is required
- `manifest.webmanifest`, `sw.js`, `icons/` — PWA install/offline support
- `.nojekyll` — prevents GitHub Pages from running Jekyll
