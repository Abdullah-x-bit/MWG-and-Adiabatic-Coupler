# Polarization Splitter-Rotator (PSR): MWG + Adiabatic Coupler

Lumerical simulation scripts reproducing the polarization splitter-rotator of
Luo et al. [1], built on a 220 nm SOI platform with air cladding.

**Course:** NANENG 470, Introduction to Silicon Integrated Photonics
**Instructor:** Dr. Mohamed Farahat Hameed
**Team:** Zeyad Emad, Abdullah Ibrahim, Mohammed Elsayed

## What the device does

| Block | Function | Solver |
|-------|----------|--------|
| Multimode waveguide grating (MWG) | Reflects input TM0 and converts it to backward TE1 (Bloch mode hybridization in a mini-stopband). TE0 passes through. | Lumerical FDTD |
| Adiabatic coupler (AC) | Converts the backward TE1 into forward TE0 at the cross (CRO) port. | Lumerical MODE (EME) |

Full write-up: [`docs/Final_Report.pdf`](docs/Final_Report.pdf)

## Repository layout

```
.
├── mwg/                      # Multimode waveguide grating (FDTD)
│   ├── MWG_draw.lsf          # Geometry
│   ├── MWG_run_TM0.lsf       # TM0 input simulation
│   └── MWG_run_TE0.lsf       # TE0 input simulation
├── ac/                       # Adiabatic coupler (EME)
│   ├── PSR_AC_draw.lsf       # Geometry (two tapered waveguides)
│   ├── PSR_AC_sim_setup.lsf  # EME solver, cell groups, ports, monitors
│   ├── PSR_AC_sim.lsf        # Run + propagation sweep (Fig. 8a of [1])
│   └── standalone/
│       ├── AC.lsf            # All-in-one EME script (draw + setup + sweep)
│       └── Mode.lsf          # Standalone geometry + mode setup variant
├── docs/
│   └── Final_Report.pdf
├── LICENSE
└── README.md
```

## How to run

Scripts call each other by name (for example `MWG_run_TM0.lsf` calls
`MWG_draw`), so **keep each folder's scripts together and set the Lumerical
working directory to that folder**.

**MWG (Lumerical FDTD)**
1. Open FDTD and set the script working directory to `mwg/`.
2. Run `MWG_run_TM0.lsf` for TM0 input, and `MWG_run_TE0.lsf` for TE0 input.

**AC (Lumerical MODE, EME)**
1. Open MODE and set the script working directory to `ac/`.
2. Run `PSR_AC_sim_setup.lsf` (it calls `PSR_AC_draw` first).
3. Run `PSR_AC_sim.lsf` for the EME run and the L1 propagation sweep.

Alternatively, run `ac/standalone/AC.lsf` on its own.

## Key parameters

| Parameter | Value |
|-----------|-------|
| Si thickness / BOX | 220 nm / 2 um |
| MWG period / width / corrugation | 414 nm / 900 nm / 100 nm |
| MWG periods N | 50 (this work), 200 (paper) |
| AC top waveguide width | 900 nm to 700 nm |
| AC bottom waveguide width | 400 nm to 100 nm |
| AC gap | 120 nm |
| AC length L1 | 160 um simulated, 350 um fabricated in [1] |
| AC wavelength | 1.546 um |

## Known limitations

- MWG uses N = 50 periods instead of 200, which lowers conversion efficiency.
- MWG and AC are simulated separately, so the combined PSR response
  (insertion loss, extinction ratio, crosstalk) is not covered.
- The tapered grating ends of the MWG are not modelled.

## Reference

[1] Y. Luo et al., "Polarization splitter-rotator based on multimode waveguide
grating," *Crystals*, vol. 11, no. 10, p. 1170, 2021.
https://doi.org/10.3390/cryst11101170
