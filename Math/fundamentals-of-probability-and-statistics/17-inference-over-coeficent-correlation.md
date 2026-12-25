# 17 Inference on the Correlation Coefficient

The correlation $\rho = \rho_{X, Y}$ measures the linear association between two random variables (see [11 Covariance and Correlation](11-covariance-and-correlation.md)). It is a parameter of their joint distribution, so in practice it is **unknown** and we must estimate it from a sample.

## 17.1 Sample Correlation Coefficient

We observe both variables on the same $n$ individuals, which gives a sample of **pairs** $((X_1, Y_1), \dots, (X_n, Y_n))$.

**Definition (sample correlation coefficient).** The **Pearson sample correlation coefficient** is

$$
R = \frac{S_{XY}}{S_X S_Y} \qquad \text{with} \qquad S_{XY} = \frac{1}{n-1} \sum_{i=1}^{n} (X_i - \bar{X}_n)(Y_i - \bar{Y}_n)
$$

where $S_{XY}$ is the **sample quasi-covariance**, and $S_X = \sqrt{S_{XX}}$ and $S_Y = \sqrt{S_{YY}}$ are the **sample quasi-standard deviations**. Here $S_{XX}$ is the quasi-variance $S^2$ of the $X_i$ (see [15 Introduction to Statistical Inference](15-introduction-to-statistic-inference.md)), and $S_{YY}$ is that of the $Y_i$.

The factor $\frac{1}{n-1}$ cancels, so the divisor $n$ gives the same $R$.

$$
R = \frac{\sum_{i=1}^{n} (X_i - \bar{X}_n)(Y_i - \bar{Y}_n)}{\sqrt{\sum_{i=1}^{n} (X_i - \bar{X}_n)^2} \sqrt{\sum_{i=1}^{n} (Y_i - \bar{Y}_n)^2}}
$$

$R$ is the natural estimator of $\rho = \frac{\text{Cov}[X, Y]}{\sigma_X \sigma_Y}$, because it replaces each parameter with its estimation. $\rho$ is a fixed number, but $R$ is a **statistic** that changes from sample to sample.

## 17.2 Distribution of R under Zero Correlation

Even if $\rho = 0$, $R$ is almost never exactly $0$, because the sample is random. To decide if an observed $R$ is compatible with $\rho = 0$, we need its distribution in that case.

**Theorem.** For a simple random sample of $n \ge 3$ pairs from a **bivariate normal** distribution with $\rho = 0$,

$$
R^\ast = \sqrt{n-2} \ \frac{R}{\sqrt{1 - R^2}} \sim t_{n-2}
$$

where $t_{n-2}$ is the Student's t distribution (see [16 Sampling Distributions of the Mean and Variance](16-mean-and-variance-sample-distributions.md)). $R^\ast$ contains no unknown parameter, so it is the basis of the **hypothesis test** for $\rho = 0$.

> [!NOTE]
> **Zero correlation and independence**
>
> In general, $\rho = 0$ does not imply independence. For a **bivariate normal** distribution it does, so the test of $\rho = 0$ is also a test of independence. Independence makes the models simpler.

## 17.3 Application to Two Assets

To build an efficient and diversified portfolio, a manager must know how the prices of the assets move together.

- **High positive correlation.** The assets tend to rise and fall together, which **increases the risk**.
- **Correlation near zero.** The assets give **diversification**, which reduces the risk.

**From prices to pairs.** We observe the prices $S_A(t_i)$ and $S_B(t_i)$ of two assets at the same $n + 1$ times $t_i = i \Delta t$, for $i = 0, 1, \dots, n$. Their **log-returns** give $n$ pairs $(X_i, Y_i)$.

$$
X_i = \log\left( \frac{S_A(t_i)}{S_A(t_{i-1})} \right) \qquad \text{and} \qquad Y_i = \log\left( \frac{S_B(t_i)}{S_B(t_{i-1})} \right) \qquad \text{for } i = 1, \dots, n
$$

We assume that the pairs are a simple random sample from a bivariate normal distribution, where $\rho$ is the theoretical correlation of the log-returns.

**Example (test of independence).** An analyst calculates $R$ from $n = 30$ pairs of log-returns. If $\rho = 0$, then

$$
R^\ast = \sqrt{28} \ \frac{R}{\sqrt{1 - R^2}} \sim t_{28}
$$

A very large $|R^\ast|$ is improbable for $t_{28}$, so it is evidence against $\rho = 0$.

- **$R = 0.1$** gives $R^\ast \approx 0.53$. A value at least as extreme has probability $0.60$, so $R$ is compatible with $\rho = 0$, but this does not prove that $\rho = 0$.
- **$R = 0.5$** gives $R^\ast \approx 3.06$. A value at least as extreme has probability $0.005$, which is evidence of correlation.
