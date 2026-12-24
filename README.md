# Same Dose, Different Light?

Beamline for Schools 2027 — supporting calculations for the proposed EJ-212 experiment at CERN CLEAR.

We want to measure whether EJ-212 produces different light per gray when the same electron dose arrives in approximately 40 ns instead of 80 ns.

## Run the calculations

Open `notebooks/FLASH_model.ipynb` in Google Colab or Jupyter and run all cells in order. The notebook requires no external data. It includes the equations, parameters, plots and numerical outputs used to plan the experiment.

For a local environment:

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/FLASH_model.ipynb
```

The notebook was executed with Python 3.13.5, NumPy 2.3.5, SciPy 1.17.0 and Matplotlib 3.10.8.

## Files

- `notebooks/FLASH_model.ipynb` — excitation model, spatial dose, beam-width sensitivity, earlier ROI study, tile-based statistics and optical planning.
- `notebooks/author_data_audit.ipynb` — optional audit of the privately supplied EJ-212 spreadsheet; requires an authorised local copy.
- `figures/` — regenerated numerical plots from the main notebook. These are supporting plots, not exact copies of the proposal's illustrations.

## Parameters

| Quantity | Value |
|---|---|
| Electron energy | 200 MeV |
| Bunches per train | 120 |
| Frequencies | 1.5 and 3 GHz |
| Train charge | 2.4 and 8.4 nC |
| Gaussian RMS widths | 2 mm |
| EJ-212 tile | 20 × 20 × 1 mm |
| Central square | 3 × 3 mm |
| Outer ring | 3.5–4.5 mm radii |
| Nominal decay time | 2.4 ns |
| Illustrative nonlinear coefficient | 0.01 Gy⁻¹ ns⁻¹ |

The nonlinear coefficient is assumed, not measured. The dose conversion uses an approximate stopping power and the optical calculation uses generic sensor and throughput assumptions. The proposed camera and lens combination, working distance and beam settings still require confirmation.

## Numerical checks

| Quantity | Model output |
|---|---|
| Peak doses from charge | 19.10 and 66.85 Gy |
| Mean central dose (rounded 67 Gy peak) | 55.94 Gy |
| Mean outer-ring dose | 9.13 Gy |
| Central timing contrast | −3.108% |
| Central error for 2.05 mm beam using 2.00 mm map | −4.017% |
| Centre-to-ring mapping error | −8.220% |
| Planning interval half-width, 10 tiles | 2.931 percentage points |

The interval calculation assumes a tile-level standard deviation of 2 percentage points and an absolute bias bound of 1.5 percentage points. Neither is an experimental measurement.

## Data access

We thank the researchers who supplied the EJ-212 measurements associated with Giguère et al. (2025), [doi:10.1088/1361-6560/adc234](https://doi.org/10.1088/1361-6560/adc234). The original spreadsheet is not redistributed here. The optional audit notebook can be run by someone with authorised access to the workbook.

## Acknowledgements

We used ChatGPT to assist with experimental design, numerical modelling, code development, figure generation and editing.
