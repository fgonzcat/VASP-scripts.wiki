# Convergence Test for Evolution of Blocker Average

This script analyzes the convergence behavior of quantities obtained from [`~/scripts/blocker_average`](~/scripts/blocker_average).  
It is particularly useful for checking the **running average** of any time-evolving quantity, such as energy or pressure, or similar time-series data files.

The main output is a **Convergence Quality** metric and an estimate of how many steps are required for the system to be considered converged.

---

## 📜 Script

```bash
#!/usr/bin/env bash
#------------------------------------------------------------------------------------------------|
#  CONVERGENCE TEST FOR EVOLUTION OF BLOCKER AVERAGE                                             |
#                                                                                                |
# This code analyzes the output of ~/scripts/blocker_average                                     |
# It assumes you have the running average F_ev.dat, tot_press_ev.dat or similar in the folders.  |
# The output is the Convergence_Quality                                                          |
#                                                                                                |
# Felipe Gonzalez                                                          Berkeley, 08/27/2025  |
#------------------------------------------------------------------------------------------------|


files="$@"  # all arguments at execution time
for file in $files
do
 echo "f(n)= xinf + A*exp(-sqrt(n/tau)); xinf=-1000;A=-10;tau=300; fit [1000:][] f(x) '$file' u 2:4 via xinf,A,tau;  set print 'fit.log'; print sprintf('%.15g %.8g  %.8g', xinf, A, tau)" | gnuplot >& /dev/null
 read xinf A tau  <<<  `awk '{print $1,$2,$3}' fit.log `; rm fit.log
 awk -v xinf=$xinf -v A=$A -v tau=$tau -v name=$file 'END {xn=$4;xnE=$5; epsilon=10;fx=sprintf("f(x)= %.3f + %.3f*exp(-sqrt(x/%.3f))", xinf, A, tau);  printf("%-12s   %-55s  Convergence_Quality=  %6.2f %", name, fx, 100 * ( exp( -sqrt((xn-xinf)^2) / (epsilon*xnE) )) )  }' $file
 awk -v xinf=$xinf 'NR>1{n=$2; xn=$4;xnE=$5; d=sqrt((xn-xinf)^2); if (d<xnE) {good++; if (good==5){ M=n; exit} } else good=0;  }END{if (M*1>1) printf "  Converged_after_step_n= %i\n",M; else printf "  # NOT YET CONVERGED (may need more steps)\n"}' $file
done
```


This script:

1. Reads one or more data files provided as arguments.  
2. Fits the running average to an **exponential relaxation model**:  

```math
  f(t) = x_{\infty} + A  e^{-t/\tau}
```

   where  
   - $ x_{\infty} $ = converged value  
   - $ A $ = amplitude of deviation  
   - $ \tau $ = decay timescale  

3. Computes a **Convergence Quality** percentage, quantifying how close the current estimate is to the asymptotic value.  
4. Determines if the series has converged by checking when the fluctuations remain consistently within statistical error bars.


## ⚙️ Usage
From the terminal,
```bash
./convergence_test.sh F_ev.dat tot_press_ev.dat ...
```

You can pass one or multiple files as arguments. The script will process each file sequentially.


## 📂 Input Format
Each input file is assumed to contain time evolution of averages in columns.

In particular, the script uses:
- Column 2: Step index ($n$)
- Column 4: Running average value ($x_n$)
- Column 5: Error estimate ($\sigma_n$)

⚠️ Make sure your data files follow this convention.


## 📊 Output
For each file, the script prints:

- The fitted function parameters formatted expression of the fitted function ($x_\infty,A,\tau$)
- Convergence Quality (%), measuring how statistically reliable the current average is
- Whether the series has converged, and if so, after how many steps

## Example
```bash
F_ev.dat     f(x)= -100.123 + -5.678*exp(-sqrt(x/250.321))   Convergence_Quality=   94.87 %
  Converged_after_step_n= 12500
```

If convergence is not achieved yet:
```bash
tot_press_ev.dat   f(x)= -55.432 + -3.210*exp(-sqrt(x/310.567))   Convergence_Quality=   72.15 %
  # NOT YET CONVERGED (may need more steps)
```

## 🔍 Interpretation
### Convergence Quality (%)
- Close to 100% → excellent convergence
- ~70–90% → acceptable but might benefit from more sampling
- <70% → likely unconverged
### Converged_after_step_n
First step index $n$, where the observable consistently remains within its error bar for 5 consecutive steps.
If missing, more steps are required.

## ✍️ Author
Felipe Gonzalez
Berkeley, 08/27/2025