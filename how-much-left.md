# how-much-left.sh — Estimate Remaining VASP Runtime

## 🧩 Overview
`how-much-left.sh` is a Bash utility for estimating the **remaining runtime** of ongoing or completed VASP DFT-MD simulations by parsing the `OUTCAR` file.

It computes average loop times, elapsed wall time, and projected time left based on completed ionic steps.

---

## 🧰 Features

- Estimates **elapsed** and **remaining** time in minutes, hours, or days  
- Calculates **velocity** in steps/hour and steps/min  
- Reports **average LOOP and LOOP+** times  
- Supports analyzing **multiple directories** at once  

---

## ⚙️ Usage

### Analyze the current directory
```bash
./how-much-left.sh
```

### Analyze specific runs
```bash
./how-much-left.sh rho2.25 rho2.30 rho2.35
```

- The script will look for OUTCAR inside each directory provided.

## 📤 Example Output
```bash
Analyzing /home/user/project/rho2.25/OUTCAR
Elapsed:  1.99805 hrs, 415 steps.
Left:     19.955 days, 99585 steps.
Velocity: 207.937 steps/hour ( 3.46562 steps/min )
<LOOP>=  1.51214 sec <LOOP+> 17.3325 sec
```

## 📄 Requirements
The following standard Unix utilities must be available:
- grep, awk, bc, sed, tr, realpath



---

## 📈 How It Works

1. **Reads** the number of ionic steps completed from `LOOP+` lines in `OUTCAR`.  
2. **Sums** the elapsed time across steps to find total wall time.  
3. **Extracts** `NSW` (total planned steps) to estimate how many steps remain.  
4. **Computes** the midpoint and last timing values to estimate the *velocity* (steps/hour).  
5. **Reports** average `LOOP:` and `LOOP+` times for quick performance diagnostics.

---

## 🧪 Example Workflow

```bash
cd ~/simulations/MgSiO3/
~/scripts/how-much-left.sh rho2.25 rho2.30
```

This prints, for each OUTCAR file:
- Elapsed time in hours or days
- Number of steps completed and remaining
- Velocity (steps/hour and steps/min)
- Mean electronic and ionic loop durations


## 🧑‍🔬 Author
Felipe González

Developed for VASP runtime monitoring and automation in high-pressure simulations.