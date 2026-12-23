<div align="center">

# Marcos Piedrabuena
**Aerospace Engineer · Quantitative Developer**
Madrid, Spain

&nbsp;

*Building things that -may- fly, trade, and automate.*

</div>

&nbsp;

## About

Aerospace engineer by training, software developer by passion. I work across domains that share the same DNA: physical modelling, data-driven decisions, and systems that run unattended — keen on working on autonomous systems in simulated or real environments.

My professional background is in jet engine performance simulation, virtual environment development, and Linux platform engineering. On my own time, I build algorithmic trading systems and automation tools — anything that benefits from rigour and code.

**Education**
- BSc Aerospace Engineering — ETSIAE, Universidad Politécnica de Madrid
- MSc Aerospace Engineering — ETSIADI, Universitat Politècnica de València

&nbsp;

## What I work on

**CFD & Aerodynamic Optimization** — Surrogate-based optimization loops that couple CFD solvers with metamodels (Kriging, RBF) to reduce computational cost. Interested in closing the full redesign cycle: geometry parametrization, automated meshing, CFD evaluation, and surrogate-guided search with tools like SMT, SU2, OpenFOAM, and ANSYS Fluent. Increasingly using PyFluent to script and automate Fluent sessions programmatically, enabling tight integration between the solver and Python-based optimization frameworks.

**Aerospace & Simulation** — Jet engine performance modelling, virtual environments for training and simulation, DNS turbulence studies, Linux platform development.

**Quantitative Finance** — End-to-end trading pipelines: market screening, relative strength ranking, automated execution, risk management, and walk-forward backtesting.

**Computational Photography** — Scanning, interpreting and developing analog film: colour science, sensitometry and a Rust image engine behind a native macOS interface, down to the USB driver of the scanner.

**Automation & Media** — Content tooling, AI-assisted workflows, and anything that removes repetitive work from the equation.

&nbsp;

## Tech

| | |
|---|---|
| **Languages** | Python · Rust · Swift · MATLAB · C++ · JavaScript |
| **Data** | NumPy · Pandas · Matplotlib · SQL |
| **ML & GPU** | LightGBM · PyTorch · CuPy · wgpu / WGSL (Metal) |
| **Optimization** | SMT · SciPy · EGO / Bayesian Optimization · Latin Hypercube Sampling |
| **CFD & Simulation** | ANSYS Fluent · PyFluent · SU2 · OpenFOAM · X-Plane SDK · OpenFlight · SimConnect |
| **Apps** | SwiftUI · AppKit · C ABI / FFI · SQLite |
| **Infrastructure** | Linux · systemd · Raspberry Pi · Git · Docker · FastAPI · Cloudflare |

&nbsp;

## Projects

**Open source**
- [CedarLabs](https://github.com/cedarcreeks/CedarLabs) — native macOS lab for analog film: scan, interpret, develop (Rust engine built on LightCraft, GPU develop through wgpu/Metal, SwiftUI); in progress
- [CedarScan](https://github.com/cedarcreeks/CedarScan) — film and photo scanning on today's macOS with 226 Epson models, plus an open-source Rust driver for the Perfection V100
- [Fujilink](https://github.com/cedarcreeks/Fujilink) — copies photos from a Fujifilm camera to a Mac over the camera's own Wi-Fi, read-only by design (Swift); not yet tried with a real camera
- [EHMbrAIn](https://github.com/cedarcreeks/EHMbrAIn) — AI-based vs traditional engine health monitoring on a synthetic CFM56-7B fleet
- [optNACA](https://github.com/cedarcreeks/optNACA) — surrogate-based NACA airfoil optimization (SMT + XFOIL)
- [gpu-backtester](https://github.com/cedarcreeks/gpu-backtester) — GPU-accelerated point-in-time equity backtester (CuPy)

**Upstream**
- [LightCraft](https://github.com/storytold/lightcraft) — proposed a faster colour noise reduction on the GPU with the same output, bit for bit ([#6366](https://github.com/storytold/lightcraft/issues/6366)), and reported, with a patch, film white points measured up to 7 % too dense ([#6395](https://github.com/storytold/lightcraft/issues/6395))

**In progress (private)**
- **Thalos** — automated US equities trading system, running 24/7 on a Raspberry Pi 5
- **TiresIAs** — systematic, pre-registered quant research on the S&P 500, paper-traded every week
- **kyoma** — undervalued-housing tracker for Madrid

&nbsp;

## Currently

- Building CedarLabs, a computational darkroom for analog film
- Running and auditing Thalos in production
- Building surrogate-based optimization pipelines for aerodynamic shape design
- Exploring cross-platform deployment across Linux, Windows, macOS, and mobile
- Researching AI-augmented engineering workflows

&nbsp;

<div align="center">

Open to collaborations at the intersection of engineering and software.

&nbsp;

[LinkedIn](https://linkedin.com/in/) · [Email](mailto:mpiedrabuenamunoz@gmail.com)

</div>
