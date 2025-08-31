# Climate DT Bias Adjustment Validation (Precipitation & Temperature)

This repository provides a Jupyter notebook to assess the bias adjustment applied to precipitation and temperature from climate models within Climate Digital Twin (Climate DT) simulations.

The workflow uses CLI tools from the [bias_adjustment](https://git.ufz.de/destine_cats/bias_adjustment) repository (as used in Climate DT) and selected tools from the [mhm-tools](https://git.ufz.de/mhm/mhm-tools.git) repository (development branches).

---

## Objective

Demonstrate the correctness of the bias-adjustment implementation.

---

## Climate DT Simulations Used

1. **3-member historical ensembles**
   - **Period:** 1990–2014 (25 years)  
   - **Model:** IFS–NEMO  
   - **Domain/Resolution:** Europe, ~10 km horizontal

---

## Repository Contents

- `ba-results-validation.ipynb` – main validation notebook.

---

## Requirements (high level)

- Python environment capable of running Jupyter notebooks
- Access to the `bias_adjustment` CLI and selected `mhm-tools` utilities (make sure they are installed and on your `PATH`)

---

## How to Use

1. Install/activate an environment with Jupyter and the required CLI tools.
2. Open `ba-results-validation.ipynb`.
3. Follow the notebook cells to reproduce the validation figures and metrics.

---

## License

© 2025–2030 Helmholtz-Zentrum für Umweltforschung GmbH – UFZ.
