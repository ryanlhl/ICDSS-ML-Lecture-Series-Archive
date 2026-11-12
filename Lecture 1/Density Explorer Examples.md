# Example joint densities for the Density Explorer

Copy one expression (the code line under each heading) into the
**Joint distribution f(x, y) =** box of `Lecture 1 Density Explorer.html`.

The widget rescales the expression to integrate to 1, so constants in front do not matter,
except as relative weights inside a mixture. Each density below has more than 99.9% of its
mass inside [-25, 25]², so f is about 0 at the edges of the plots.

## 1. Banana density

A curved ridge along y = 0.05x² − 10.
X ~ N(0, 6²); given X = x, Y ~ N(0.05x² − 10, 2²).

```
exp(-x**2/72 - (y - 0.05*x**2 + 10)**2/8)
```

## 2. Single-mode Gaussian, correlated

Centre (2, −1), both standard deviations 6, correlation 0.8.

```
exp(-((x - 2)**2 - 1.6*(x - 2)*(y + 1) + (y + 1)**2) / 25.92)
```

## 3. Bimodal Gaussian mixture

| Weight | Centre   | sd |
|--------|----------|----|
| 60%    | (−8, −6) | 4  |
| 40%    | (9, 7)   | 5  |

```
0.6/16*exp(-((x + 8)**2 + (y + 6)**2)/32) + 0.4/25*exp(-((x - 9)**2 + (y - 7)**2)/50)
```

## 4. Multimodal Gaussian mixture, 4 modes with different weights

| Weight | Centre     | sd  |
|--------|------------|-----|
| 40%    | (−12, −10) | 3   |
| 30%    | (10, −12)  | 3.5 |
| 20%    | (−9, 11)   | 3   |
| 10%    | (10, 9)    | 4   |

```
0.4/9*exp(-((x + 12)**2 + (y + 10)**2)/18) + 0.3/12.25*exp(-((x - 10)**2 + (y + 12)**2)/24.5) + 0.2/9*exp(-((x + 9)**2 + (y - 11)**2)/18) + 0.1/16*exp(-((x - 10)**2 + (y - 9)**2)/32)
```

## Notes on writing your own

- A Gaussian bump with centre (a, b) and standard deviation s:

  ```
  exp(-((x - a)**2 + (y - b)**2) / (2*s**2))
  ```

- In a mixture, multiply each bump by `weight / s**2`, so that the weights are each bump's
  true share of the probability (as in 3 and 4 above).
- Keep centres within about 3–4 standard deviations of the edges (±25), so that f is about
  0 there.
