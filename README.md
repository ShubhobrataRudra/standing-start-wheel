# Standing start

[Open the interactive wheel](https://shubhobratarudra.github.io/standing-start-wheel/)

A wheel starts from rest. Two sensors agree to first order, yet their leading variances can differ by a factor of eleven. Change the sensor while keeping the motion fixed to see why.

## Run

- **Browser** — Open the link above or download `index.html` and open it locally. The standalone copy is named `StandingStart.html`. The app runs offline. The book icon opens this guide online.
- **MATLAB** — If you have the companion file, open its folder in MATLAB R2022b or later and run `StandingStart`. Run `StandingStart('test')` for numerical checks. No add-on toolbox is required.

## Three experiments

| Choose | Action | What to look for |
|---|---|---|
| Independent | Switch from **y** to **Z**. | V₆ falls from 11/360 to 1/360. The bracket stays fixed and the endpoint term vanishes. |
| Zero leading term | Compare **V₆** and **Variance**. | V₆ is zero. The full variance is positive and starts at order T¹². |
| Shared driver | Set **T** to 1.50 s and select **Min at T**. | The finite-time optimum is λ ≈ 1.3737. The short-time optimum is 1. |

## Controls

| Control | Meaning |
|---|---|
| y, Z, Mix λ | The output is g = y − λxθ/2. Here x is forward displacement, y is lateral displacement and θ is heading in radians. The buttons select λ = 0 and λ = 1. |
| Min at T | Selects the least-variance λ in this sensor family. Select again after changing the motion. |
| Horizon T | Duration in seconds. |
| Correlation c | Correlation of the two Brownian acceleration drivers, from −1 to 1. |
| Forward qᵥ, Turning qω | Acceleration intensities in m²/s³ and rad²/s³. |
| R = ρT⁶, Fixed R | One observation of g has independent, zero-mean noise. Set its variance R directly or set the coefficient ρ. The slider uses a logarithmic scale. |
| Replay, scrub, New path | Follow the green trajectory or change the seed. Blue trajectories show other draws. The view scales automatically. |
| Reset | Restores the independent experiment and seed 67. |

## Read the results

**Mean** and **Variance** use the full rolling-wheel model. The short-time variance is approximately V₆T⁶. The coefficient splits into two parts.

- **Bracket** = qᵥqω(1 − c²)/360. This is the minimum leading coefficient.
- **Endpoint** = qᵥqω(1 + c²)(1 − λ)²/36. At λ = 1 this term vanishes.

The variance plot compares the full model (solid blue, circle) and the short-time prediction (dashed green, square). The error plot compares four estimates of the same selected output. Both plots divide by T⁶. The headline variance and mean squared error (MSE) are unscaled.

| Estimate | Rule |
|---|---|
| EKF | The first-order extended Kalman filter freezes diffusion at rest and returns zero. |
| True mean | Uses the full mean without an observation update. |
| Corrected | Uses the leading mean and variance to weight the observation. |
| Best affine | Uses the full mean and variance to minimise MSE among affine estimates. |

**Predicted** is the MSE reported by the leading approximation. **Corrected MSE** evaluates that estimator using the full moments. Hold λ fixed when comparing estimator performance. Changing λ changes the quantity being estimated.

## Export

| Browser menu | MATLAB output | Contents |
|---|---|---|
| Results · JSON | `experiment.mat` | Settings, seed, optimum, current moments, gains and risks |
| Time sweep · CSV | `time.csv` | Fixed sensor over 0.01–1.50 s, including the selected horizon |
| Sensor sweep · CSV | `sensor.csv` | 151 values of λ at the chosen horizon |
| Sample path · CSV | `path.csv` | 421 samples of the selected trajectory and signal |
| Charts · SVG | `charts.pdf` | Both plots in vector format |

In MATLAB, **Export** writes all five files to a new subfolder. In the browser, choose one download at a time. In the data tables, `floor6` and `endpoint6` are coefficients. Multiply by T⁶ for variance contributions. The fields `reported`, `ekf`, `centred`, `corrected` and `best` contain unscaled errors.

## Reproducibility

The trajectory uses 420 time steps, trapezoidal velocity integration and midpoint heading. Changing the seed affects only the illustration and path export. Both implementations compute moments using Gaussian quadrature. For the shared driver, the browser uses closed forms with small-argument series and MATLAB uses Gauss–Hermite quadrature.
