# Standardization vs. Normalization

## 1. Standardization vs. Normalization — Difference Table

*In this comparison, normalization refers to the commonly used min-max scaling method.*

| No. | Basis | Standardization (Z-score) | Normalization (Min-Max) |
|---:|---|---|---|
| 1 | Meaning | Rescales data using its mean and standard deviation | Rescales data to a fixed range |
| 2 | Formula | \(z = \frac{x-\mu}{\sigma}\) | \(x' = \frac{x-x_{min}}{x_{max}-x_{min}}\) |
| 3 | Parameters | Mean and standard deviation | Minimum and maximum |
| 4 | Output range | No fixed range | Usually [0, 1] |
| 5 | Mean | Approximately 0 on fitted data | Not necessarily 0 |
| 6 | Standard deviation | Approximately 1 on fitted data | Not necessarily 1 |
| 7 | Outlier effect | Sensitive to outliers through mean and standard deviation | Sensitive to outliers through minimum and maximum |
| 8 | Distribution | Does not make data normally distributed | Does not make data normally distributed |
| 9 | Interpretation | Shows how many standard deviations a value is from the mean | Shows relative position between the fitted minimum and maximum |
| 10 | Negative values | Can produce negative values | Usually non-negative for values within the fitted range [0, 1] |
| 11 | New data | New values can be above or below the training distribution | New values can fall outside [0, 1] if outside training extrema |
| 12 | Common applications | SVM, PCA, logistic regression, regularized linear models | Neural networks and distance-based methods when a bounded range is useful |
| 13 | Best suited for | Data where centering and variance scaling are useful | Data where a fixed range is desirable |
| 14 | Main limitation | Does not bound values to a fixed interval | Extreme values can compress most observations into a narrow range |

## 2. Types of Standardization and Related Scaling Methods

| No. | Method | Formula | Main Use |
|---:|---|---|---|
| 1 | Z-score Standardization | \(z = \frac{x-\mu}{\sigma}\) | Centers data at 0 and scales to unit standard deviation |
| 2 | Robust Scaling | \(x' = \frac{x-\text{Median}}{Q_3-Q_1}\) | Useful when data contains outliers |
| 3 | Max-Absolute Scaling | \(x' = \frac{x}{\max(|X|)}\) | Scales values to approximately [-1, 1] while preserving zero values |

## 3. Types of Normalization

| No. | Method | Formula | Main Use |
|---:|---|---|---|
| 1 | Min-Max Normalization | \(x' = \frac{x-x_{min}}{x_{max}-x_{min}}\) | Maps values to [0, 1] |
| 2 | Decimal Scaling | \(x' = \frac{x}{10^j}\) | Moves decimal point until values have magnitude below 1 |
| 3 | L1 Normalization | \(\mathbf{x}' = \frac{\mathbf{x}}{\sum_i |x_i|}\) | Makes the sum of absolute vector values equal to 1 |
| 4 | L2 Normalization | \(\mathbf{x}' = \frac{\mathbf{x}}{\sqrt{\sum_i x_i^2}}\) | Makes the vector's Euclidean length equal to 1 |

## 4. Numerical Comparison

Given:

`X = [10, 20, 30, 40, 50]`

Mean = 30, population standard deviation ≈ 14.142, minimum = 10, maximum = 50.

| Original Value | Standardized (Z-score) | Min-Max Normalized |
|---:|---:|---:|
| 10 | -1.414 | 0.00 |
| 20 | -0.707 | 0.25 |
| 30 | 0.000 | 0.50 |
| 40 | 0.707 | 0.75 |
| 50 | 1.414 | 1.00 |

## 5. When to Use Which Method?

| Situation | Recommended Method |
|---|---|
| Features need mean-centering and unit variance | Standardization |
| Data contains significant outliers | Robust Scaling |
| A fixed [0, 1] range is required | Min-Max Normalization |
| Sparse data with meaningful zeros | Max-Absolute Scaling |
| Each sample is a vector and magnitude should be controlled | L1 or L2 Normalization |
| Feature values are highly right-skewed | Consider a log transformation |

## 6. Important Notes

| Point | Note |
|---|---|
| Normal distribution | Standardization does not make data normally distributed |
| Outliers | Neither standardization nor min-max normalization automatically removes outliers |
| Data leakage | Fit the scaler on training data only; use the same fitted scaler on test data |
| Constant feature | A feature with zero range or zero standard deviation needs special handling |
| Algorithm choice | Tree-based models are generally less sensitive to feature scaling than distance-based models |
| Terminology | Normalization can mean different transformations; min-max scaling and vector normalization are not the same operation |
