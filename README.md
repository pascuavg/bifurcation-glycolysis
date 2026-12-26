# Glycolysis Bifurcation Analysis

Numerical bifurcation analysis of the Sel'kov model of glycolysis. As the
parameter $b$ increases (with $a = 0.1$), the steady state loses stability at
$b \approx 0.42$, the system oscillates, and it regains stability at $b \approx 0.79$;
both are Hopf bifurcations.

$$
\begin{aligned}
\frac{dx}{dt} &= -x + ay + x^2 y \\
\frac{dy}{dt} &= b - ay - x^2 y
\end{aligned}
$$

`bifurcation_diagram.ipynb` has the analysis and both figures. The model and
its Jacobian are in `src/model.py`, the time integration in `src/solver.py`,
and the fixed-point search and stability check in `src/continuation.py`.

To run it, create the environment from `environment.yml` and open the notebook
from this folder:

```
conda env create -f environment.yml
conda activate glycolysis-bifurcation
jupyter notebook bifurcation_diagram.ipynb
```
