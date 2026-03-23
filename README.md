# F1 Circuit Risk Analysis & Experimental Report

---

## Problem
- Why are some F1 circuits significantly more prone to incidents?
- This project quantifies circuit-level risk and investigates which design features contribute most to race incidents.

## Key findings

1. **PC1 (Accident Intensity)** is the primary component of risk, explaining 55.9% of the variance

2. **Straight Ratio** shows a moderate negative correlation with risk (-0.41), making it a key design factor affecting circuit safety

3. **Street circuits** have significantly higher risk than permanent circuits (approximately 2.7 times higher)

4. High-risk circuit group (Azerbaijan, Saudi Arabia, Monaco) have risk scores far exceeding those of low-risk groups

---

## Method

### Step 1: Circuit Accident Rate Analysis

- **Data Integration**: Four indicators: safety car, red flag, fatal accident, total accident, race_num
- **Probability Analysis**: Calculation method: accident_num / race_num

---

### Step 2: Circuit Characteristic Analysis (Feature Engineering)

#### Sample Size
- Selected 30 representative circuits

#### Feature Selection
| Feature | Calculation Method | Meaning |
|---------|-------------------|---------|
| Street Circuit | 0 / 1 | Whether it is a street circuit |
| Speed Pressure | Longest straight / Track length | Straight ratio |
| Handling Complexity | Number of corners / Track length | Corner density (corners/km) |
| Track Tolerance | Top speed / Minimum width | Speed-width ratio |

#### Overall Data Overview
- Analyzed 30 F1 circuits
- Evaluation metrics: Accident rate, safety car deployment rate, retirement rate, fatal accident rate
- Design features: Straight ratio, corner density, speed-width ratio

---

### Step 3: PCA Principal Component Analysis

- **Objective**: Dimensionality reduction of three accident probability types

- **PC1 (55.9%)** reflects risk type (fatal vs safety car)
- **PC3 (16.3%)** has all positive loadings but small variance

- **Final Approach**: Abandoned PCA dimensionality reduction, used the loadings from the most comprehensive PC3 as weighting basis, calculated risk scores using weighted sum of three risk probabilities

---

#### Why Red Flag Rate (RF) Weight is Only 2.3%

##### 1. Information Overlap
Fatal accidents (Fatal) inevitably involve red flags, creating high correlation between Fatal and RF. PCA automatically identifies this relationship and assigns higher weights to the more explanatory Fatal.

##### 2. Practical Scarcity
In F1 racing, red flags are already rare; non-fatal red flags (e.g., due to weather, track debris) are even rarer. The 2.3% PCA weight precisely reflects the actual proportion of such events in overall risk.

##### 3. Weight Decomposition (Based on PC3 Loadings)
| Metric | Loading | Meaning |
|--------|---------|---------|
| Fatal | 0.715 | Fatal accidents and accompanying red flags |
| SC | 0.699 | Safety car incidents |
| RF | 0.023 | Unique contribution of non-fatal red flags |

##### 4. Conclusion
The low RF weight does not mean the metric is unimportant, but rather that its information is already absorbed by Fatal. Retaining the 2.3% weight both avoids double counting and preserves independent explanatory power for "pure red flags" (e.g., weather, debris).

---

### Step 4: Spearman Correlation Analysis

- **Objective**: Quantify the relationship between circuit design features and comprehensive risk index

- **Why Spearman (not Pearson)?**

| Comparison | Pearson | Spearman |
|------------|---------|----------|
| Data Assumption | Normal distribution | No distribution assumption |
| Applicability | Large samples, linear relationships | Small samples, monotonic relationships |
| Robustness | Sensitive to outliers | Insensitive to outliers |

- **Reasons for choosing Spearman in this experiment**:
  1. Sample size too small to satisfy normal distribution assumption
  2. Robust to extreme values like Azerbaijan's exceptionally long straight
  3. Capable of detecting monotonic relationships, not just linear ones

- **Experimental Results Analysis**:
  **Whether a circuit is a street circuit is the most important factor determining risk (ρ = 0.74)**.

- Street circuits have significantly higher risk indices than permanent racing circuits, mainly due to:
  - Small runoff areas
  - Walls close to the track
  - Mistakes easily leading to accidents

---

#### Additional Experiment: Excluding Street Circuit Effects, Analyzing Only Permanent Circuits

##### Experimental Results Analysis
- **Straight ratio** is a significant risk factor for permanent circuits
- Within permanent circuits, geometric features begin to play a role

##### Possible Explanation
Risk in street circuits is primarily determined by environmental factors (walls, runoff areas), while risk in permanent circuits is more related to track geometric features (number of corners).

---

### Step 5: Hierarchical Clustering: Automatically grouping circuits to observe whether clustering results correlate meaningfully with average risk

- **Result Analysis**:
- **Clustering is effective**, grouping results align with common sense logic
- Validates PCA findings: **Street is the strongest predictor of risk (ρ = 0.74)**

---

## Model Limitations

- Small sample size (n=23), conclusions represent observational trends
- Some features have p-values > 0.05, correlations should be interpreted with caution
- Recommend validating conclusions with additional season data

---

*Report completed: March 2026*