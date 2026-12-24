# BL4S-2027-FLASH
Simulating and testing the light-flash timing of EJ-212 plastic detectors at CERN.

# Same Dose, Different Light?

We propose investigating whether the light yield per unit absorbed dose of an EJ-212 plastic scintillator changes with the temporal structure of an electron beam at CERN CLEAR.

This repository contains the numerical calculations, simulations and apparatus design supporting our proposal.

## Contents

- `notebooks/` : Excitation modelling, spatial dosimetry, beam-profile sensitivity, statistical analysis and optical calculations.
- `figures/` : Figures used in our proposal.
- `CAD/` : Experimental apparatus designed in Fusion 360.
- `proposal/` : Experiment proposal and LaTeX source.

## Reproducing our calculations

Open the Jupyter notebooks in Google Colab or a local Python environment with the required dependencies installed. Then run all cells in order. The notebooks contain the parameters, equations and assumptions used to generate our numerical results.

## Model parameters

| Parameter | Value |
|---|---|
| Electron energy | 200 MeV |
| Bunches per train | 120 |
| Bunch frequencies | 1.5 and 3.0 GHz |
| Train charges | 2.4 and 8.4 nC |
| Nominal RMS beam width | 2 mm |
| Scintillator | EJ-212 |
| Nominal decay time | 2.4 ns |
| Illustrative nonlinear coefficient | 0.01 Gy⁻¹ ns⁻¹ |

The nonlinear coefficient is an assumed model parameter and not a measured material constant, our simulations informed the design of the proposed experiment.

