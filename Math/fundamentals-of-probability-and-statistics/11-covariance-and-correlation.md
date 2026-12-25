# 11 Covariance and Correlation

Marginal distributions describe each component of a random vector on its own, but they miss the dependence structure between variables (see [8 Multivariable Distributions](08-multivariable-distributions.md)). Just as univariate moments summarize a single distribution (see [9 Expected Value](09-expected-value.md) and [10 Variance, Skewness and Kurtosis](10-variance-skewness-and-kurtosis.md)), **multivariate moments** summarize joint behavior, with **covariance** and **correlation** measuring linear association.

## 11.1 Bivariate Moments

Let $(X, Y)$ be a pair of continuous random variables with joint density $f(x, y)$. For discrete variables, replace the double integral with a double sum over the joint PMF $p(x, y)$.

**Definition (bivariate moments about the origin).** For $r, s \in \mathbb{N} \cup \lbrace 0 \rbrace$, the raw moment of order $(r, s)$ is

$$
\alpha_{rs} = E[X^r Y^s] = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} x^r y^s f(x, y) dx dy
$$

The most used cases are $\alpha_{10} = E[X]$, $\alpha_{01} = E[Y]$, and the cross-moment $\alpha_{11} = E[XY]$. When $X$ and $Y$ are independent, $f(x, y) = f_X(x) f_Y(y)$ and the moment factors as $\alpha_{rs} = E[X^r] E[Y^s]$.

**Definition (bivariate moments about the mean).** With $\mu_X = \alpha_{10} = E[X]$ and $\mu_Y = \alpha_{01} = E[Y]$, the central moment of order $(r, s)$ is

$$
\mu_{rs} = E[(X - \mu_X)^r (Y - \mu_Y)^s] = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} (x - \mu_X)^r (y - \mu_Y)^s f(x, y) dx dy
$$

The key order-2 central moments are the marginal variances $\mu_{20} = V[X]$ and $\mu_{02} = V[Y]$, and the mixed central moment $\mu_{11} = \text{Cov}[X, Y]$.

## 11.2 Covariance

**Definition (covariance).** The **covariance** of two random variables $X$ and $Y$ with finite second moments is their mixed central moment $\mu_{11}$.

$$
\text{Cov}[X, Y] = E[(X - \mu_X)(Y - \mu_Y)]
$$

Expanding the product and applying linearity of expectation gives the standard **calculation formula**.

$$
\text{Cov}[X, Y] = E[XY] - E[X] E[Y] = \alpha_{11} - \alpha_{10} \alpha_{01}
$$

Whenever either variable has mean zero, this simplifies to $\text{Cov}[X, Y] = E[XY]$, a shortcut that appears constantly in time-series and financial models.

For example, in [8 Multivariable Distributions](08-multivariable-distributions.md), where $X \sim U(0, 1)$ and $Y \mid X = x \sim U(0, x)$, we found $E[X] = \frac{1}{2}$, $E[Y] = \frac{1}{4}$, and $E[XY] = \frac{1}{6}$, so $\text{Cov}[X, Y] = \frac{1}{6} - \frac{1}{2} \cdot \frac{1}{4} = \frac{1}{24}$. It is positive because larger values of $X$ allow larger values of $Y$.

### Properties of Covariance

For random variables $X, Y, Z$ with finite variances and constants $a, b, c, d \in \mathbb{R}$:

- **Symmetry.** $\text{Cov}[X, Y] = \text{Cov}[Y, X]$.
- **Variance as a special case.** $\text{Cov}[X, X] = V[X]$.
- **Scaling.** $\text{Cov}[aX, bY] = ab \text{Cov}[X, Y]$. Setting $Y = X$ and $b = a$ explains why $V[aX] = a^2 V[X]$.
- **Translation invariance.** $\text{Cov}[X + c, Y + d] = \text{Cov}[X, Y]$.
- **Bilinearity.** $\text{Cov}[aX + bY, Z] = a \text{Cov}[X, Z] + b \text{Cov}[Y, Z]$.
- **Constants.** $\text{Cov}[X, c] = 0$.

**Linear association only.** The sign of $\text{Cov}[X, Y]$ tells whether $X$ and $Y$ tend to move together ($> 0$) or in opposite directions ($< 0$) **linearly**. Independence always implies $\text{Cov}[X, Y] = 0$, but the converse is false, because two variables can have a strong nonlinear relationship and still have zero covariance (for instance, $X$ uniform on $\lbrace -1, 0, 1 \rbrace$ and $Y = X^2$; see [9 Expected Value](09-expected-value.md)).

> [!NOTE]
> **Population vs. sample covariance**
>
> For $n$ observed pairs $(x_1, y_1), \dots, (x_n, y_n)$ with sample means $\bar{x}$ and $\bar{y}$, the empirical counterpart replaces the expectation with an average, $\frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})$ (or dividing by $n - 1$ for the unbiased sample estimator in statistics).

## 11.3 Correlation

Because covariance depends on the units of $X$ and $Y$, its raw magnitude is hard to interpret. Dividing by the product of standard deviations normalizes it into a dimensionless number in $[-1, 1]$.

**Definition (Pearson correlation coefficient).** For random variables $X$ and $Y$ with $0 < \sigma_X, \sigma_Y < \infty$, the **correlation** is

$$
\rho_{X, Y} = \frac{\text{Cov}[X, Y]}{\sigma_X \sigma_Y}
$$

- **Bounds.** $-1 \le \rho_{X, Y} \le 1$.
- **Extremes ($\rho_{X, Y} = \pm 1$).** $X$ and $Y$ satisfy an exact deterministic linear relationship $Y = aX + b$ (with $a > 0$ for $+1$ and $a < 0$ for $-1$).
- **Uncorrelated ($\rho_{X, Y} = 0$).** No linear association ($\text{Cov}[X, Y] = 0$), though nonlinear dependence may still exist.
- **Scale and shift invariance.** $\rho_{aX + b, cY + d} = \text{sgn}(ac) \rho_{X, Y}$ for any $a, c \neq 0$.

> [!NOTE]
> **Correlation vs. causation**
>
> Simple correlation does not imply causation because omitted confounding variables can drive both series at once (e.g., height and cognitive test scores correlate in children because both grow with age). In econometrics, multiple regression aims to isolate causal effects through partial or semipartial correlations by controlling for confounders so that the residual error behaves as unpredictable white noise—balancing omitted-variable bias against multicollinearity when too many redundant regressors inflate estimator variance.

## 11.4 Mean Vector and Covariance Matrix

For a random vector $\mathbf{X} = (X_1, \dots, X_n)^T \in \mathbb{R}^n$, first- and second-order moments organize cleanly into a vector and a matrix.

**Mean vector.** It collects the marginal expectations.

$$
\boldsymbol{\mu} = E[\mathbf{X}] = \begin{pmatrix}
E[X_1] \\
\vdots \\
E[X_n]
\end{pmatrix} \in \mathbb{R}^n
$$

**Covariance matrix.** It is the $n \times n$ expected outer product of the centered vector with itself.

$$
\Sigma = E[(\mathbf{X} - \boldsymbol{\mu})(\mathbf{X} - \boldsymbol{\mu})^T] = \begin{pmatrix}
V[X_1] & \text{Cov}[X_1, X_2] & \cdots & \text{Cov}[X_1, X_n] \\
\text{Cov}[X_2, X_1] & V[X_2] & \cdots & \text{Cov}[X_2, X_n] \\
\vdots & \vdots & \ddots & \vdots \\
\text{Cov}[X_n, X_1] & \text{Cov}[X_n, X_2] & \cdots & V[X_n]
\end{pmatrix}
$$

Its diagonal entries are the variances $\sigma_i^2 = V[X_i]$ and its off-diagonal entries are the covariances $\sigma_{ij} = \text{Cov}[X_i, X_j]$. Every valid covariance matrix satisfies two structural properties:

- **Symmetric.** $\Sigma^T = \Sigma$, since $\text{Cov}[X_i, X_j] = \text{Cov}[X_j, X_i]$.
- **Positive semidefinite (PSD).** For every deterministic vector $\mathbf{a} \in \mathbb{R}^n$, the number $\mathbf{a}^T \Sigma \mathbf{a}$ is a variance, so it cannot be negative.

$$
\mathbf{a}^T \Sigma \mathbf{a} = V[\mathbf{a}^T \mathbf{X}] \ge 0
$$

Replacing each entry $\sigma_{ij}$ with $\rho_{X_i, X_j} = \frac{\sigma_{ij}}{\sigma_i \sigma_j}$ gives the **correlation matrix** $R$, which has ones on the diagonal and is likewise symmetric and positive semidefinite.

> [!NOTE]
> **Practical caveats in quantitative finance**
>
> - **Invalid calibrated matrices.** When pricing multi-asset products, calibrating pairwise implied correlations independently across different liquid market instruments can yield a matrix that is not positive semidefinite, breaking Monte Carlo simulation. In practice, one projects it onto the nearest valid PSD correlation matrix under a chosen norm.
> - **Beyond linear dependence.** A mean vector and covariance matrix fully characterize a multivariate normal distribution, but for general distributions they capture only linear comovement. Modeling the full joint dependence structure requires **copulas** in a static setting or **stochastic processes** dynamically.
