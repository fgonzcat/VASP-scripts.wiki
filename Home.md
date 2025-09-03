# Welcome to the VASP-scripts Wiki!
by Felipe Gonzalez

This repository contains a collection of Bash utilities to post-process and analyze **VASP** simulation outputs.  
The scripts are designed to simplify the extraction of thermodynamic and statistical information from **molecular dynamics** and **static calculations**.

---

## 📂 Available Scripts


### 🔹 [get-TP.sh](https://github.com/fgonzcat/VASP-scripts/wiki/get-TP)
Obtain **Temperature, Pressure, and Energies** as a function of time from MD simulations.  
Generates a suite of `.dat` files with averages of key thermodynamic quantities:

- **Kin.dat** → Kinetic energy \( E_{\text{KIN}} \)  
- **press.dat** → External pressure (no ideal gas correction)  
- **totpress.dat** → External + ideal gas correction (instantaneous T)  
  - *press_KS.dat* → External (Kohn-Sham, DFT pressures only)  
  - *totpress_KS.dat* → External + ideal gas correction (Kohn-Sham only)  
- **F.dat** → Free energy \( F = U_{\text{el}} - TS_{\text{el}} = \text{Pot} + E_{\text{ENTRO}} \)  
  - *F_KS.dat* → Free energy (Kohn-Sham, DFT TOTEN)  
- **F_ion-electron.dat** → Ion-electron free energy (KS + ML combined)  
- **Etotal.dat** → Total energy \( E_{\text{total}} = \text{TOTEN} + E_{\text{KIN}} + ES + EPS \)  
- **Pot.dat** → Potential energy (a.k.a. "energy without entropy")  
  - *Pot_KS.dat* → Potential energy (Kohn-Sham only)  
- **E.dat** → Thermodynamic total energy \( \langle E \rangle = \frac{3}{2}NkT + \text{Pot} \)  

📌 **Usage examples:**
```bash
./get-TP.sh T-*
./get-TP.sh T-{25,30,53}00
./get-TP.sh Fe206
```




### 🔹 [Convergence Test](https://github.com/fgonzcat/VASP-scripts/wiki/convergence)
Analyze the convergence behavior of running averages such as free energy (`F_ev.dat`) or pressure (`tot_press_ev.dat`).  
- Fits the data to an exponential relaxation model  
- Computes a **Convergence Quality (%)**  
- Estimates the step at which convergence is achieved  




