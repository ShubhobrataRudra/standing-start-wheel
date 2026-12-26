# Rolling wheel from rest

[Open the interactive wheel](https://shubhobratarudra.github.io/standing-start-wheel/)

Two sensors on the same wheel agree to first order at rest, yet their leading variances can differ by a factor of eleven.

## Run

**Browser**  
Open the link above or save `index.html` and open it offline. The standalone file is called `StandingStart.html`. The book icon opens this guide online.

The wheel starts at rest and rolls once. With reduced motion, it opens at the end of the path. The scale on the left shows each run’s final reading g(T) in metres. Green marks the selected run and blue the others. Switch from **y** to **Z** to see the readings draw together. The scale and the paths stay fixed as you change the sensor.

**MATLAB**  
Open the folder containing `StandingStart.m` in MATLAB R2022b or later and run `StandingStart`. For the numerical checks, run `StandingStart('test')`. Both use base MATLAB.

## Three experiments

| Choose | Action | What to look for |
|---|---|---|
| Independent drivers | Switch from **y** to **Z**. | V₆ falls from 11/360 to 1/360. The bracket stays fixed as the endpoint term vanishes. |
| Vanishing leading term | Compare **V₆** and **Variance**. | V₆ vanishes, but the full variance is positive and starts at order T¹². |
| Shared driver | Set **T** to 1.50 s and select **Optimal λ<sub>T</sub>**. | The optimum shifts from 1 at short times to λ ≈ 1.3737. |

## Controls

| Control | Meaning |
|---|---|
| y, Z, Weight λ | In g = y − λxθ/2, x is forward displacement, y is lateral displacement and θ is heading in radians. The buttons select λ = 0 and λ = 1. |
| Optimal λ<sub>T</sub> | Finds the λ that minimises variance in this family. Repeat after changing the motion. |
| Horizon T | Duration in seconds. |
| Correlation c | Correlation of the two Brownian acceleration drivers, from −1 to 1. |
| Forward qᵥ, Turning qω | Acceleration intensities in m²/s³ and rad²/s³. |
| R = ρT⁶, Fixed R | A single observation of g has independent noise with zero mean. Use the logarithmic slider to set the variance R or its coefficient ρ. |
| Replay, scrub, New path | Replay the green path, move through it or change the seed. Blue paths show other draws. The view scales automatically. |
| Reset | Restores the independent experiment and seed 67. |

## Read the results

**Mean** and **Variance** use the full rolling-wheel model. At short times the variance is approximately V₆T⁶, with two contributions to V₆.

- **Bracket** = qᵥqω(1 − c²)/360. This is the minimum leading coefficient.
- **Endpoint** = qᵥqω(1 + c²)(1 − λ)²/36. At λ = 1 this term vanishes.

The variance plot compares the full model (solid blue, circle) and the short-time prediction (dashed green, square). The error plot compares four estimates of the same selected output. Both plots divide by T⁶. The headline variance and mean squared error (MSE) are unscaled.

| Estimate | Rule |
|---|---|
| EKF | The first-order extended Kalman filter freezes diffusion at rest and returns zero. |
| True mean | Uses the full mean without an observation update. |
| Corrected | Uses the leading mean and variance to weight the observation. |
| Best affine | Uses the full mean and variance to minimise MSE among affine estimates. |

**Predicted** is the MSE reported by the leading approximation. **Corrected MSE** evaluates that estimator using the full moments. Keep λ fixed when comparing estimators, as changing it changes the quantity they estimate.

## Export

| Browser menu | MATLAB output | Contents |
|---|---|---|
| Summary (JSON) | `experiment.mat` | Settings, seed, optimum, current moments, gains and risks |
| Horizon sweep (CSV) | `time.csv` | Fixed sensor over 0.01–1.50 s, including the selected horizon |
| Sensor sweep (CSV) | `sensor.csv` | 151 values of λ at the chosen horizon |
| Sample trajectory (CSV) | `path.csv` | 421 samples of the selected trajectory and signal |
| Figures (SVG) | `charts.pdf` | Both plots in vector format |

MATLAB writes all five files to a new subfolder when you select **Export**. The browser downloads one file at a time.

Multiply the coefficients `floor6` and `endpoint6` by T⁶ to obtain their contributions to the variance. The fields `reported`, `ekf`, `centred`, `corrected` and `best` contain unscaled errors.

## Reproducibility

Both apps integrate velocity over 420 steps with the trapezoidal rule and use the heading at each midpoint. The seed affects only the picture and the exported path.

Both apps use Gaussian quadrature for the independent driver. For the shared driver, MATLAB uses Gauss–Hermite quadrature. The browser uses closed forms and switches to series for small arguments.
