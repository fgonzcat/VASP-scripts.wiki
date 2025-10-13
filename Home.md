# Welcome to the VASP-scripts Wiki!
by Felipe Gonzalez
![VASP Scripts Banner](https://raw.githubusercontent.com/fgonzcat/VASP-scripts/main/VASPscripts.png)


This repository contains a collection of Bash utilities to post-process and analyze **VASP** simulation outputs.  
The scripts are designed to simplify the extraction of thermodynamic and statistical information from **molecular dynamics** and **static calculations**.

---

## 📂 Available Scripts


### 🔹 [get-TP(t).sh](https://github.com/fgonzcat/VASP-scripts/wiki/get-TP)
Obtain **Temperature, Pressure, and Energies** as a function of time from MD simulations: $T(t)$, $E(t)$, $P(t)$.
Generates a suite of `.dat` files with averages of key thermodynamic quantities:




### 🔹 [Convergence Test](https://github.com/fgonzcat/VASP-scripts/wiki/convergence)
Analyze the convergence behavior of running averages such as free energy (`F_ev.dat`) or pressure (`tot_press_ev.dat`).
- Fits the data to an exponential relaxation model
- Computes a **Convergence Quality (%)**
- Estimates the step at which convergence is achieved

### 🔹 [How Much Left (DFT-MD)](https://github.com/fgonzcat/VASP-scripts/wiki/how-much-left)
- Estimate remaining simulation time in VASP runs by analyzing the timing data in OUTCAR files.- Fits the data to an exponential relaxation model



