# Bayesian Shrinkage Regression with Gibbs Sampling

Bayesian Lasso and Bayesian Elastic Net implemented from scratch using Gibbs sampling for high-dimensional shrinkage regression and regularization analysis.

**Keywords:** Bayesian inference, Gibbs sampling, Bayesian Lasso, Bayesian Elastic Net, shrinkage regression, MCMC, high-dimensional regression

---

## 1. Project Overview

Shrinkage regression methods such as Lasso and Elastic Net are widely used for handling sparse and high-dimensional regression problems.

This project implements Bayesian versions of Lasso and Elastic Net using custom Gibbs sampling algorithms in order to compare Bayesian posterior inference with classical cross-validation-based regularization.

The project investigates whether Bayesian shrinkage methods can achieve competitive predictive performance while automatically estimating regularization strength through posterior sampling.

---

## 2. Methodology

The project implements:

- Bayesian Lasso
- Bayesian Elastic Net

using hierarchical Bayesian modeling and Gibbs sampling.

Posterior inference was performed by iteratively sampling:

- Regression coefficients ($\beta$)
- Error variance ($\sigma^2$)
- Local shrinkage parameters
- Global regularization parameters

Monte Carlo simulation experiments were conducted to evaluate predictive performance across multiple regression environments.

All Gibbs samplers were implemented entirely from scratch in Python without relying on pre-built Bayesian inference frameworks.

---

## 3. Simulation Design

Three simulated regression environments were constructed to evaluate shrinkage performance under different sparsity and correlation structures.

### Example 1 — Sparse Low-Dimensional Regression

- Small number of predictors ($p=8$)
- Sparse coefficient structure
- Several true coefficients equal to zero

This setting evaluates variable selection and sparse recovery performance.

---

### Example 2 — Dense Low-Dimensional Regression

- Small number of predictors ($p=8$)
- Dense coefficient structure
- All coefficients contribute to the response

This setting evaluates shrinkage behavior when signals are distributed across all variables.

---

### Example 3 — High-Dimensional Collinear Regression

- Larger predictor dimension ($p=40$)
- Strong multicollinearity between predictors
- Sparse and correlated coefficient structure

This setting evaluates model robustness under high-dimensional and highly correlated regression environments.

## 4. Results

Monte Carlo simulations were conducted across three regression environments in order to compare the predictive performance of Bayesian Lasso and Bayesian Elastic Net.

The results show that both Bayesian shrinkage models achieved stable predictive performance across sparse, dense, and high-dimensional regression settings.

![Monte Carlo MSE Comparison](figures/mse_comparison.png)

In low-dimensional settings (Examples 1 and 2), Bayesian Lasso and Bayesian Elastic Net produced nearly identical prediction accuracy.

Under the high-dimensional and highly collinear setting (Example 3), Elastic Net demonstrated stronger robustness and lower out-of-sample prediction error due to the additional ridge-type regularization component.

---

### Bayesian vs Frequentist Cross-Validation

The project additionally compared Bayesian posterior mean tuning against classical grid-search cross-validation.

![Bayesian vs Frequentist CV](figures/bayes_vs_cv.png)

Across all simulation settings, Bayesian posterior inference achieved prediction performance highly comparable to the best cross-validation results.

The MSE differences between Bayesian tuning and exhaustive CV search remained very small, demonstrating that posterior inference can effectively estimate regularization strength without requiring extensive tuning searches.

---

## 5. Key Findings

- Bayesian posterior tuning achieved prediction accuracy highly comparable to classical cross-validation.

- Bayesian Elastic Net performed more robustly under strong multicollinearity and high-dimensional regression settings.

- Bayesian inference jointly estimates regression coefficients and shrinkage strength through posterior sampling.

- Posterior inference avoids computationally expensive exhaustive grid-search tuning procedures.

- Both Bayesian shrinkage methods demonstrated stable predictive performance across varying sparsity and correlation structures.

---

## 6. Repository Structure

```plaintext
bayesian-shrinkage-regression/
│
├── notebooks/
│   └── bayesian_shrinkage_regression.ipynb
│
├── figures/
│   ├── mse_comparison.png
│   └── bayes_vs_cv.png
│
├── requirements.txt
└── README.md
```

---

## 7. Tools and Libraries

The project was implemented using:

- Python
- NumPy
- SciPy
- scikit-learn
- matplotlib
- Jupyter Notebook

---

## 8. Korean Summary (한국어 요약)

이 프로젝트는 Bayesian Lasso와 Bayesian Elastic Net을  
Gibbs sampling 기반으로 직접 구현한 Bayesian shrinkage regression 프로젝트입니다.

Monte Carlo simulation을 통해 sparse, dense, high-dimensional 환경에서  
Bayesian posterior inference와 classical cross-validation 기반 regularization 성능을 비교했습니다.

실험 결과, Bayesian 방식은 별도의 exhaustive grid search 없이도  
CV와 매우 유사한 예측 성능을 달성할 수 있음을 확인했습니다.
