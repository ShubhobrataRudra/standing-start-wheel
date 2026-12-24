# Standing start

A rolling wheel starts from a known rest state. Two sensors have the same first derivative at rest. Their leading variances can differ by a factor of eleven.

Open **index.html** in a browser. The page runs offline, stores nothing and needs no external libraries.

## Three experiments

1. Choose **Independent** and switch between **y** and **Z**. The leading coefficient changes from 11/360 to 1/360 for unit intensities. The bracket term stays fixed.
2. Choose **Zero leading term**. The leading variance vanishes. The trigonometric model still gives a positive variance of order T¹².
3. Choose **Shared driver**, set T to 1.50 s and select **Minimum at T**. The full variance in the sensor family is smallest near λ = 1.3737. The short-time minimiser is λ = 1.

The observation is the selected sensor plus independent, zero-mean additive noise. Choose either a fixed variance R or a scaled variance ρT⁶. The first-order EKF freezes diffusion along the deterministic resting trajectory. The corrected estimator uses the leading mean and variance. Best affine uses the full moments. All risks in a given comparison refer to one target.

## Reading the plots

The sensor is g = y − λxθ/2. The acceleration intensities qᵥ and qω have units m²/s³ and rad²/s³. The correlation c ranges from −1 to 1. Angles are in radians.

- The solid blue curve and circle show the full wheel model. The dashed green curve and square show the short-time prediction. Both plots divide the vertical quantity by T⁶.
- The two variance contributions are qᵥqω(1−c²)/360 and qᵥqω(1+c²)(1−λ)²/36. Multiply their sum by T⁶ to obtain the leading variance. The leading mean is c√(qᵥqω)(1−λ)T³/6.
- **Minimum at T** solves a quadratic variance minimisation within this family at the current horizon. Select it again after changing motion parameters.
- The green path is the selected draw. Blue paths show other draws. The wheel is drawn to a display scale. Replay and scrubbing affect only the illustration. New path changes the seeded draw. The path uses 420 time steps, trapezoidal velocity increments and midpoint heading. It never enters the moment calculation.

## Exports

| Choice | Contents |
|---|---|
| Current results | JSON with inputs, seed, finite-time optimum, moments, gains and risks |
| Time sweep | CSV for 150 horizons from 0.01 to 1.50 s at the selected sensor |
| Sensor sweep | CSV for 151 λ values from 0 to 1.5 at the selected horizon |
| Sample path | CSV of the complete selected draw, including time, state and sensor |
| Both charts | Editable vector SVG with inputs and a small Rudra signature on each panel |

The CSV fields mean, variance, meanLead, varLead, reported, ekf, centred, corrected and best are unscaled. Multiply floor6 and endpoint6 by T⁶ before comparing them with a raw variance. The reported field is the predicted corrected risk. The corrected field uses the actual moments.

The HTML implementation combines a 24 × 24 Gauss–Legendre rule on a split time domain with the Gaussian closed form for shared forcing. Short-argument series avoid cancellation near perfect correlation. No Brownian path sampling is used in the plots.
