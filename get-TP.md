# VASP-scripts
> Originally developed at Berkeley, 05-21-18

Shell scripts to analyze **VASP simulations**, mostly molecular dynamics (MD).

These scripts allow you to obtain **Temperature, Pressure, and Energies** as a function of time from MD simulations.  



---

## Usage

```bash
/home/fgonzalez/scripts/get-TP(t).sh T-*
/home/fgonzalez/scripts/get-TP(t).sh T-{25,30,53}00
/home/fgonzalez/scripts/get-TP(t).sh Fe206
```


## 📂 Summary of Generated Files

| File                   | Description |
|------------------------|-------------|
| `Kin.dat` | Kinetic energy (`EKIN`) |
| `press.dat` | External pressure only (just external, no ideal gas correction) |
| `totpress.dat` | External + ideal gas correction (instantaneous $T(t)$, ($P_{\rm ig}(t) = NkT(t)/V$) |
| `tot_press.dat` | External + ideal gas correction (fixed thermostat T, ($P_{\rm ig} = Nk\langle T\rangle/V$) — **prefer this one** |
| `press_KS.dat` | When activating Machine Learning: external pressure (just Kohn-Sham, DFT pressures) |
| `totpress_KS.dat` | When activating Machine Learning: external + ideal gas correction with instantaneous $T(t)$ (just Kohn-Sham, DFT pressures) |
| `F.dat` | Electronic Free Energy (`TOTEN =` $F = U_{el} - TS_{el} =$ `Pot + EENTRO`) [EENTRO = $-TS$]. When activating Machine Learning: `TOTEN = Pot` because `F = ion-electron TOTEN = ML energy without entropy = Pot.dat`] |
| `F_KS.dat` | When activating Machine Learning: free energy TOTEN (just Kohn-Sham, DFT TOTEN) |
| `F_ion-electron.dat` | The `see above ion-electron   TOTEN`  =  `free  energy   TOTEN`) (In ML, contains both KS and ML TOTEN combined)
| `Etotal.dat` | `ETOTAL = TOTEN + EKIN + ES + EPS` (includes thermostat energy) |
| `Pot.dat` | Energy without entropy. When activating Machine Learning: ML energy without entropy. Note: misnomer, may contain entropy. |
| `Pot_KS.dat` | When activating Machine Learning: energy without entropy (just Kohn-Sham, DFT energies) |
| `E.dat` | Thermodynamic total energy: `<E> = 3/2 NkT + energy without entropy` |
| `E_KS.dat` | When activating Machine Learning: `Pot_KS + 3/2 NkT` |