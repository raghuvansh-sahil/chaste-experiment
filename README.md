# Lunar Regolith Thermal Conductivity Analysis (ChaSTE - Chandrayaan-3)

This project analyzes calibrated temperature data from the **ChaSTE** (Chandra’s Surface Thermophysical Experiment) payload aboard **ISRO’s Chandrayaan-3 Vikram Lander** to estimate the **thermal conductivity of high-latitude lunar regolith** at the **Shiv Shakti** landing site.

It reproduces the **in-situ thermal conductivity measurements** reported in  
[*Thermal conductivity of high latitude lunar ChaSTE-Nature-Scientific Report*](https://drive.google.com/file/d/1bC9O3_rhoBtITkITzXbRAm_AxkYIN8II/view?usp=sharing).

## 🔍 Objectives

- Clean, aggregate and organize different phases of calibrated data from ChaSTE
- Identify and isolate **two heating events** during nominal operation
- Fit **ln(time)** vs **temperature** curves using transient heat conduction theory
- Estimate **thermal conductivity (k)** using ISRO’s published calibration formula

## 🛰️ Data Source

- Official **calibrated CSV files** from ISRO's *Chandrayaan-3 ChaSTE* experiment

## 📈 Key Results

| Heating Cycle | Estimated Thermal Conductivity (k)  |
|---------------|-------------------------------------|
| First Peak    | 0.01270 W/m·K                       |
| Second Peak   | 0.01191 W/m·K                       |

These results align closely with ChaSTE’s published in-situ values of **0.0115 ± 0.0008 W·m⁻¹·K⁻¹** and **0.0124 ± 0.0009 W·m⁻¹·K⁻¹**, confirming consistency between this analysis and ISRO’s official findings.

## 🚀 Steps to Run
1. **Clone the repository**
    ```bash
    git clone https://github.com/raghuvansh-sahil/chaste-experiment
    cd chaste-experiment
    ```
2. **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```
3. **Run the Jupyter Notebook**
    ```bash
    jupyter notebook calibrated_notebook.ipynb
    ```