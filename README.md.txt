# EV Battery Digital Twin

A software-only digital twin of lithium-ion cells for EV applications, built from public experimental data (no hardware). The aim is a fast, validated cell model that can be combined with a state estimator (EKF) and with thermal and aging models, and used to compare two chemistries: an NCA/NMC-type cell and an LFP cell.

**Status: work in progress.** The first chemistry (Panasonic NCR18650PF, NCA) has a complete pipeline from raw data to validated model. The LFP cell, the SOC estimator, the thermal and aging models, the ANSYS work and the dashboard are planned and not built yet. See the Roadmap section.

**Author:** Srishti Kumari | [ksrishti517@gmail.com](mailto:ksrishti517@gmail.com)

# Summary

| **Item**                                | **Result**                                                         |
|-----------------------------------------|--------------------------------------------------------------------|
| Cell                                    | Panasonic NCR18650PF (NCA), 2.9 Ah nominal, 25 °C                  |
| Model                                   | 2RC equivalent circuit, SOC-dependent R0, R1, C1, R2, C2           |
| Fitted on                               | 1C HPPC pulses only (14 SOC levels)                                |
| Validated on                            | UDDS, LA92, US06 drive cycles (not used in the pulse fit)          |
| Voltage RMSE, baseline                  | 17.5 mV (UDDS), 23.1 mV (LA92), 31.9 mV (US06)                     |
| Voltage RMSE, after calibration on UDDS | 13.9 mV (UDDS), 18.0 mV (LA92, held out), 27.6 mV (US06, held out) |
| Usable SOC range                        | about 0.13 to 1.0                                                  |

# Key findings

1. **Error follows cycle severity.** The model was fitted at 1C, and the RMSE rises from the gentle urban cycle (UDDS) to the aggressive ones (LA92, US06), which reach about 7C.

2. **The discharge branch of the OCV curve beats the average of charge and discharge.** The cell rests on the discharge side of its hysteresis loop, and using that branch cut the RMSE by 11 to 15 mV on all three cycles (see the table below). This choice was made while looking at US06 and then confirmed on UDDS and LA92.

3. **Resistance is U-shaped in SOC.** R0 is lowest (about 19 to 22 mΩ) between SOC 0.3 and 0.8 and rises toward both ends, sharply below SOC 0.15.

4. **Resistance falls as current rises.** In the HPPC data the 10 s resistance drops from about 49 to 40 mΩ going from 0.5C to 6C at full charge, so 1C parameters overstate the resistance at higher drive-cycle currents. A single resistance scale of 0.888 (fitted on UDDS) improved the held-out cycles.

5. **R0 + R1 is well determined, but their split is not.** The fast RC time constant (about 0.15 to 0.35 s) spans only a few samples, so the sum (about 30 to 40 mΩ) is reliable and the individual values are less so.

6. **NMC and LFP behave differently in simulation.** A PyBaMM DFN run at 1C shows a steadily sloping NMC voltage and a flat LFP plateau near 3.2 V. This is the reason LFP SOC is harder to estimate from voltage, and the planned EKF work will quantify it on real data.

# Results

## Validation on drive cycles (25 °C)

![Model vs measurement on three drive cycles](results/figures/ecm_validation_all_cycles_25C.png)

*Measured and modelled terminal voltage (left) and error (right).*

**Baseline model (fitted on 1C pulses only), discharge-branch OCV:**

| **Cycle** | **RMSE** | **MAE** | **Mean error** | **Max error** |
|-----------|----------|---------|----------------|---------------|
| UDDS      | 17.5 mV  | 13.6 mV | +11.2 mV       | 167 mV        |
| LA92      | 23.1 mV  | 18.6 mV | +15.7 mV       | 284 mV        |
| US06      | 31.9 mV  | 26.1 mV | +13.9 mV       | 346 mV        |

**After a three-parameter calibration on UDDS** (effective capacity 2.969 Ah, starting-SOC offset -0.006, resistance scale 0.888):

| **Cycle** | **Role**    | **RMSE** | **MAE** | **Mean error** | **Max error** |
|-----------|-------------|----------|---------|----------------|---------------|
| UDDS      | calibration | 13.9 mV  | 10.5 mV | +3.7 mV        | 154 mV        |
| LA92      | held out    | 18.0 mV  | 14.3 mV | +10.5 mV       | 276 mV        |
| US06      | held out    | 27.6 mV  | 22.4 mV | +15.8 mV       | 366 mV        |

**OCV choice** (baseline model, RMSE):

| **Cycle** | **Average of charge and discharge** | **Discharge branch** |
|-----------|-------------------------------------|----------------------|
| UDDS      | 33.0 mV                             | 17.5 mV              |
| LA92      | 38.2 mV                             | 23.1 mV              |
| US06      | 43.1 mV                             | 31.9 mV              |

## OCV-SOC curve

Extracted from a C/20 (0.145 A) discharge and charge. The discharge capacity was 2.997 Ah and the charge capacity 2.616 Ah. The curve is treated as unreliable below SOC 0.1.

![OCV-SOC curve](results/figures/ocv_soc_panasonic_25C.png)

## Fitted 2RC parameters

Fitted at the 1C (2.9 A) pulse of each SOC level, using the 10 s pulse and 200 s relaxation. Selected rows:

| **SOC** | **R0 [mΩ]** | **R1 [mΩ]** | **tau1 [s]** | **R2 [mΩ]** | **tau2 [s]** | **Fit RMSE [mV]** |
|---------|---------------|---------------|----------------|---------------|----------------|---------------------|
| 0.999   | 24.4          | 15.6          | 0.15           | 22.7          | 31.3           | 1.2                 |
| 0.805   | 22.4          | 10.9          | 0.36           | 28.5          | 31.3           | 1.3                 |
| 0.515   | 19.4          | 11.4          | 0.16           | 20.2          | 33.2           | 1.1                 |
| 0.225   | 21.9          | 16.0          | 0.15           | 29.8          | 42.7           | 1.6                 |
| 0.128   | 34.8          | 48.3          | 0.87           | 40.5          | 31.8           | 3.9                 |
| 0.079   | 43.0          | 114.2         | 2.53           | 210.9         | 147.4          | 7.1                 |

The full table is in `data/processed/ecm_params_panasonic_25C.csv`.

![ECM parameters vs SOC](results/figures/ecm_params_panasonic_25C.png)

## Simulation reference (PyBaMM)

A DFN electrochemical model for an NMC cell (`Chen2020`) and an LFP cell (`Prada2013`) at 1C, in `notebooks/01_pybamm_first_run.ipynb`. These are simulations from published parameter sets, not measured data.

# Method

**Process flow:**

- Public dataset (Panasonic 18650PF) → C/20 test → OCV-SOC curve → ECM simulation
- Public dataset (Panasonic 18650PF) → HPPC pulses → 2RC parameters (R0, R1, C1, R2, C2 vs SOC) → ECM simulation
- Public dataset (Panasonic 18650PF) → Drive cycles → Validation on UDDS, LA92, US06
- ECM simulation → Validation on UDDS, LA92, US06 → Calibration on UDDS, test on held-out cycles

1. **Data handling.** MATLAB `.mat` files are converted to clean tables with a discharge-positive current convention. Integrated current agrees with the dataset’s Ah counter to within 0.005% (2.586 Ah against 2.586 Ah on US06), so coulomb counting is consistent.

2. **OCV-SOC.** The C/20 discharge and charge branches are each scaled to a 0 to 1 SOC axis. Their average and their half-gap (about 15 to 25 mV mid-range, reflecting resistance and hysteresis) are both saved.

3. **Pulse fitting.** The HPPC test has 14 SOC levels and five pulse currents (0.5C to 6C, 10 s each, about 20 minutes of rest between pulses), logged at 10 Hz. A discrete-time 2RC model is fitted to the 1C pulse and its relaxation using bounded least squares with several starting points. SOC for each pulse comes from the dataset’s Ah counter. Pulses cut short by the 2.5 V cutoff were excluded.

4. **Validation.** The model is run on each drive cycle from a rested start, with measured current as input and SOC advanced by coulomb counting.

5. **Calibration.** Capacity, a starting-SOC offset and an overall resistance scale are fitted on UDDS and tested on LA92 and US06. A Numba-compiled version of the model keeps each run well under a second.

# Limitations

These are known and are part of the result.

1. **One cell, one temperature.** Everything here is for a single Panasonic NCR18650PF (NCA) at 25 °C. The dataset includes colder tests, but they have not been analysed yet.

2. **Charge/discharge capacity mismatch.** In the C/20 test the cell gave 2.997 Ah on discharge but accepted 2.616 Ah on charge. The cause is not established, and the dataset’s Readme has not been checked for an explanation.

3. **Unresolved SOC offset.** Reading SOC from the rested voltage before each pulse differs from the Ah-counter SOC by up to about 0.036 even with the discharge-branch OCV (about 0.05 with the averaged curve). Hysteresis explains most of it, but not all.

4. **No hysteresis state.** The model uses the discharge branch of the OCV curve, so a charge-heavy cycle would probably fit worse.

5. **Low SOC.** Below SOC 0.13 the fitted parameters become erratic (fit RMSE rises to 7 mV at SOC 0.079), so the model is used from about SOC 0.13 upward. Error scatter grows near the end of each cycle for the same reason.

6. **One excluded point.** The pulse fit at SOC 0.612 was an outlier (R2 of 74 mΩ and a longer time constant than its neighbours) and was dropped from the lookup tables. A possible cause is incomplete relaxation before that pulse, which has not been verified.

7. **Unexplained peaks.** Peak voltage errors reach about 350 mV on US06, with spikes recurring roughly every 10 minutes. Candidate causes (resistance at about 7C versus the 1C fit, or a sampling offset at sharp current steps) have not been tested.

8. **Calibration is limited.** It uses one cycle, the roles of the cycles have not been swapped, and the contribution of each of the three parameters has not been separated. The fitted values are effective parameters that absorb several modelling errors, not measured quantities.

9. **Late-cycle drift.** The model voltage runs a few tens of mV above the measurement near the end of each cycle. Calibration reduces this on UDDS and LA92 but not on US06.

# Roadmap

- [x] Repository structure, data loaders, sign-convention and unit checks
- [x] PyBaMM DFN reference simulations (NMC and LFP)
- [x] OCV-SOC extraction (NCA cell)
- [x] 2RC parameter fit from HPPC pulses (NCA cell)
- [x] Validation on three drive cycles and calibration on one
- [ ] LFP dataset: OCV, pulse fit and validation
- [ ] Extended Kalman Filter for SOC, with wrong-initial-SOC tests, compared across chemistries
- [ ] Temperature dependence (0, -10 and -20 °C data are available for the NCA cell)
- [ ] Lumped thermal model, validated against the temperature-rise tests
- [ ] Capacity fade and SOH/RUL estimation
- [ ] ANSYS 3D thermal model and reduced-order surrogate
- [ ] Streamlit dashboard replaying data as a live stream

# Repository structure

```
ev-battery-twin/
├── data/
│   ├── raw/            (not tracked: download the dataset, see below)
│   └── processed/      cleaned US06 table, OCV curve, fitted parameters,
│                       validation and calibration summaries
├── notebooks/          01_pybamm_first_run.ipynb, 02_ecm_panasonic.ipynb
├── python/             model and loader modules (planned)
├── matlab/             ECM and estimator code (planned)
├── ansys/              3D thermal model (planned)
├── results/
│   └── figures/        plots used in this README
└── docs/
```

# Reproducing the results

**Data.** Download “Panasonic 18650PF Li-ion Battery Data” from Mendeley Data: <https://data.mendeley.com/datasets/wykht8y7tg/1>. The raw files are large and are not included in this repository. From the `25degC` folder you need:

- the C/20 OCV test (`C20 OCV and 1C discharge tests_start_of_tests`)
- the HPPC pulse file (`5 pulse disch`, the `5Pulse_HPPC` file)
- the drive cycles `US06`, `UDDS` and `LA92` (`Drive cycles`)

**Run.** The notebooks are written for Google Colab.

1. Upload the `.mat` files above to the Colab session.

2. Run `notebooks/02_ecm_panasonic.ipynb` from the top. It needs `numpy`, `pandas`, `scipy`, `matplotlib` and `numba`.

3. `notebooks/01_pybamm_first_run.ipynb` needs `pip install pybamm`.

The processed files in `data/processed/` (OCV table, fitted parameters, validation and calibration summaries) let you inspect the results without the raw files.

# Data source and credit

Cell data: P. Kollmeyer et al., *Panasonic 18650PF Li-ion Battery Data*, Mendeley Data, <https://data.mendeley.com/datasets/wykht8y7tg/1>. Please see the dataset page for its license and citation terms. This project is independent and is not affiliated with the dataset authors.

# Tools

Python (NumPy, pandas, SciPy, Matplotlib, Numba, PyBaMM) in Google Colab. MATLAB and ANSYS are planned for the estimator, pack and 3D thermal work.
