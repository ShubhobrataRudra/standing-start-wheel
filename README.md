# Rolling wheel from rest

[Open the interactive wheel](https://shubhobratarudra.github.io/standing-start-wheel/)

Picture a wheel starting along a chalk line. The lateral sensor **y** measures how far the contact point strays from the line. The adjusted sensor **Z** subtracts half the forward displacement times the heading in radians. The path stays the same. How much does the spread of readings change?

## Run

**Browser**  
Open the link above or save `index.html` and open it offline. **Guide** opens this page online.

The wheel starts at rest and rolls once. With reduced motion, it opens at the end of the path. In **Plan**, the horizontal axis follows the starting direction. The wheel symbol scales with the frame. The ruler measures distance on the ground. The arrow shows the heading. The green mark on the lateral axis tracks the selected output when the displacement is large enough to see.

The four readings under the wheel follow playback. The values under **Final readings** always refer to the horizon T. Each row uses the same scale. The green dot marks the selected run and the blue strokes mark 18 more. Select either row to change sensor, or set a different weight to see a third row.

At the initial settings, the wheel finishes 30.19 cm from the line and Z reads −4.096 cm. These are readings from one run. The model gives a variance ratio Var(y) / Var(Z) of 9.271 at 0.80 s. With independent drivers, the ratio tends to 11 as T tends to zero. With perfectly correlated or anticorrelated drivers it tends to infinity.

**MATLAB**  
Open the folder containing `StandingStart.m` in MATLAB R2022b or later and run `StandingStart`. For the numerical checks, run `StandingStart('test')`. Both use base MATLAB.

## Three experiments

| Choose | Action | What to look for |
|---|---|---|
| Independent drivers | Switch from **y** to **Z**. | V₆ falls from 11/360 to 1/360. The bracket stays fixed as the endpoint term vanishes. |
| Vanishing leading term | Compare **V₆** and **Variance**. | V₆ vanishes, but the full variance is positive and starts at order T¹². |
| Shared driver | Set **T** to 1.50 s and select **Optimal λ<sub>T</sub>**. | The optimum shifts from 1 at short times to λ ≈ 1.3737. |

## Controls

In the browser, drag a slider or type a value and press Enter. On small screens, open **Motion & noise** for the remaining settings.

| Control | Meaning |
|---|---|
| y, Z, Weight λ | In g = y − λxθ/2, x is forward displacement, y is lateral displacement and θ is heading in radians. The buttons select λ = 0 and λ = 1. Drag across Fig. 2 or use its arrow keys to set λ between 0 and 1.5. |
| Optimal λ<sub>T</sub> | Finds the λ that minimises variance in this family. Repeat after changing the motion. |
| Horizon T | Duration from 0.01 to 1.50 s. |
| Correlation c | Correlation of the two Brownian acceleration drivers, from −1 to 1. |
| Forward qᵥ, Turning qω | Acceleration intensities from 0.1 to 2 in m²/s³ and rad²/s³ respectively. |
| R = ρT⁶, Fixed R | A single observation of g has independent noise with zero mean. The logarithmic slider sets R in m² or ρ in m²/s⁶ from 0.0001 to 1. |
| 3D, Plan, Heading θ | Switch between oblique and overhead views. Select the heading to switch between degrees and radians. The ruler runs parallel to the forward axis. |
| Replay, scrub, Other paths | Replay the green path, move through it or hide the other runs. The view fits all visible paths. |
| Seed, New path | Enter an integer from 0 to 999999 to repeat a run with the same settings. **New path** advances the seed. |
| Reset | Restores the independent experiment and seed 67. |

## Read the results

**Mean** and **Variance** use the full rolling-wheel model. At short times the variance is approximately V₆T⁶, with two contributions to V₆.

- **Bracket** = qᵥqω(1 − c²)/360. This is the minimum leading coefficient.
- **Endpoint** = qᵥqω(1 + c²)(1 − λ)²/36. At λ = 1 this term vanishes.

Fig. 2 compares the full model (solid blue, circle) with the short-time prediction (dashed green, square). Fig. 3 compares four estimates of the same selected output. Both plots divide by T⁶, giving units of m²/s⁶. The headline variance and mean squared error (MSE) are unscaled.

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

MATLAB writes all five files to a new subfolder when you select **Export**. The browser downloads one file at a time. The trajectory file always uses metres, seconds and radians, even when the display uses smaller units or degrees.

Multiply the coefficients `floor6` and `endpoint6` by T⁶ to obtain their contributions to the variance. The fields `reported`, `ekf`, `centred`, `corrected` and `best` contain unscaled errors.

## Reproducibility

Both apps integrate velocity over 420 steps with the trapezoidal rule and use the heading at each midpoint. The seed determines the sample paths and their sensor readings. The moments, variance ratio and estimation errors come directly from the model and stay fixed across runs.

Both apps use Gaussian quadrature for the independent driver. For the shared driver, MATLAB uses Gauss–Hermite quadrature. The browser uses closed forms and switches to series for small arguments.
