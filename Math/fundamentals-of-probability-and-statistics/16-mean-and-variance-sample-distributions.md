# 16 Sampling Distributions of the Mean and Variance

A statistic is a random variable, so it has its own **sampling distribution** (see [15 Introduction to Statistical Inference](15-introduction-to-statistic-inference.md)). It is usually difficult to find for a finite $n$, but for a **normal population** the distributions of the sample mean $\bar{X}_n$ and of the sample quasi-variance $S^2$ are known exactly for every $n \ge 2$.

In this note, $(X_1, X_2, \dots, X_n)$ is a simple random sample from a population $N(\mu, \sigma^2)$.

## 16.1 Distribution of the Sample Mean

**Theorem (sample mean of a normal population).** For every $n \ge 1$, the sample mean is also normal.

$$
\bar{X}_n = \frac{1}{n} \sum_{i=1}^{n} X_i \sim N\left(\mu, \frac{\sigma^2}{n}\right)
$$

**Proof.** A linear combination of independent normal variables is normal, so we only need the mean, by linearity, and the variance, by independence and $V[aX] = a^2 V[X]$.

$$
E[\bar{X}_n] = \frac{1}{n} \sum_{i=1}^{n} E[X_i] = \frac{n \mu}{n} = \mu \qquad \text{and} \qquad V[\bar{X}_n] = \frac{1}{n^2} \sum_{i=1}^{n} V[X_i] = \frac{n \sigma^2}{n^2} = \frac{\sigma^2}{n}
$$

**Effect of the sample size.** The center is always $\mu$, but the variance $\frac{\sigma^2}{n}$ decreases as $n$ grows. The area under the density is always $1$, so the curve becomes narrower and taller, and $\bar{X}_n$ is more concentrated around $\mu$. The figure shows this for a population $N(0, 1)$.

![Density of the sample mean for n = 2, 5, 10 and 30, with the center always at 0 and a standard deviation that decreases from 0.71 to 0.18, and a vertical arrow at 0 for the limit](Attachments/sample-mean-density.svg)

**Limit case.** As $n \to \infty$, the variance goes to $0$ and the distribution tends to a **Dirac delta** $\delta_\mu$, which puts all the probability at $\mu$.

$$
N\left(\mu, \frac{\sigma^2}{n}\right) \xrightarrow{d} \delta_\mu \qquad \text{as } n \to \infty
$$

In the limit, $\bar{X}_n$ is equal to $\mu$ with probability $1$, so it is no longer random. This agrees with the law of large numbers (see [12 Law of Large Numbers](12-law-of-large-numbers.md)).

## 16.2 Distribution of the Sample Variance

The **sample variance** $\tilde{S}^2 = \hat{\mu}_2$ has the divisor $n$, and the **sample quasi-variance** $S^2 = \frac{n}{n-1} \tilde{S}^2$ has the divisor $n - 1$ (see [15 Introduction to Statistical Inference](15-introduction-to-statistic-inference.md)).

A statistic is an **unbiased estimator** of a parameter if its expected value is equal to that parameter. $S^2$ is unbiased for $\sigma^2$, but $\tilde{S}^2$ is not.

$$
E[S^2] = \sigma^2 \qquad \text{and} \qquad E[\tilde{S}^2] = \frac{n-1}{n} \sigma^2 < \sigma^2
$$

On average, $\tilde{S}^2$ is too small, and the factor $\frac{n}{n-1}$ corrects exactly this bias, which is very small for large $n$.

## 16.3 Chi-Square Distribution

The sample variance comes from a sum of squares of normal variables, so we first need the distribution of such a sum. Here $Z, Z_1, \dots, Z_n$ are independent $N(0, 1)$ variables.

**One variable.** For $Y = Z^2$ and $y > 0$,

$$
F_Y(y) = P(Z^2 \le y) = P(-\sqrt{y} \le Z \le \sqrt{y}) = 2 \int_{0}^{\sqrt{y}} \frac{1}{\sqrt{2\pi}} e^{-z^2/2} \ dz = \int_{0}^{y} \frac{1}{\sqrt{2\pi}} t^{-1/2} e^{-t/2} \ dt
$$

The factor $2$ comes from the symmetry of the normal density, and the last step is the substitution $t = z^2$. The derivative of $F_Y$ is the density of $Y$.

$$
f_Y(y) = \frac{1}{\sqrt{2\pi}} y^{-1/2} e^{-y/2} \qquad \text{for } y > 0
$$

**Definition (chi-square distribution).** The sum of the squares of $n$ independent $N(0, 1)$ variables has a **chi-square distribution with $n$ degrees of freedom**.

$$
Y = \sum_{i=1}^{n} Z_i^2 \sim \chi_n^2
$$

**Density.** With the gamma function $\Gamma$ (see [6 Distribution Functions](06-distribution-functions.md)),

$$
f(y) = \frac{1}{2^{n/2} \Gamma(n/2)} y^{n/2 - 1} e^{-y/2} \qquad \text{for } y > 0
$$

For $n = 1$, this is the density of $Z^2$, because $\Gamma(1/2) = \sqrt{\pi}$.

**Mean and variance.** For one term, $E[Z_i] = 0$, $V[Z_i] = 1$ and $E[Z_i^4] = 3$, which is the kurtosis of the normal distribution (see [10 Variance, Skewness and Kurtosis](10-variance-skewness-and-kurtosis.md)). Then

$$
E[Z_i^2] = V[Z_i] + E[Z_i]^2 = 1 \qquad \text{and} \qquad V[Z_i^2] = E[Z_i^4] - E[Z_i^2]^2 = 3 - 1 = 2
$$

Now we add the $n$ terms. The means always add, and the variances add because the terms are independent.

$$
E[Y] = n \qquad \text{and} \qquad V[Y] = 2n
$$

Each degree of freedom adds $1$ to the mean and $2$ to the variance.

## 16.4 Fisher's Theorem

The sample variance has a chi-square distribution, except for a constant factor. Its degrees of freedom depend on whether we know $\mu$.

**Known mean.** Suppose that $\mu = 0$, so $\frac{X_i}{\sigma} \sim N(0, 1)$. The second sample moment about the origin, $\hat{\mu}_2^0$, measures the dispersion around this mean. By the definition of the chi-square distribution,

$$
\frac{n \hat{\mu}_2^0}{\sigma^2} = \sum_{i=1}^{n} \left( \frac{X_i}{\sigma} \right)^2 \sim \chi_n^2 \qquad \text{with} \qquad \hat{\mu}_2^0 = \frac{1}{n} \sum_{i=1}^{n} X_i^2
$$

**Unknown mean.** This is the usual case, where $S^2$ uses the estimation $\bar{X}_n$ in place of $\mu$.

**Theorem (Fisher).** For a normal population and $n \ge 2$,

1. $\bar{X}_n$ and $S^2$ are **independent** random variables.
2. Their distributions are

$$
\bar{X}_n \sim N\left(\mu, \frac{\sigma^2}{n}\right) \qquad \text{and} \qquad S^2 \sim \frac{\sigma^2}{n-1} \chi_{n-1}^2
$$

The second distribution is the same as $\frac{(n-1) S^2}{\sigma^2} \sim \chi_{n-1}^2$. The mean of $\chi_{n-1}^2$ is $n - 1$, so $E[S^2] = \sigma^2$, which agrees with section 16.2.

The independence is not obvious, because the formula of $S^2$ contains $\bar{X}_n$. This theorem is the basis of **confidence intervals** and **hypothesis tests** for normal populations.

> [!NOTE]
> **Why $n - 1$ degrees of freedom**
>
> The deviations $X_i - \bar{X}_n$ always have a sum of $0$, so $n - 1$ of them determine the last one. The estimation of $\mu$ uses one degree of freedom.

## 16.5 Student's t Distribution

If we know $\sigma$, the standardized sample mean is normal.

$$
\frac{\bar{X}_n - \mu}{\sigma / \sqrt{n}} \sim N(0, 1)
$$

In practice $\sigma$ is usually **unknown**, so we replace it with $S = \sqrt{S^2}$. The result is not normal, because $S$ is also random and adds uncertainty. William Sealy Gosset, who worked at the Guinness brewery and used the pseudonym **Student**, found its distribution, which is essential for inference about $\mu$, mainly with **small samples**.

**Definition (Student's t distribution).** Let $Z \sim N(0, 1)$ and $W \sim \chi_k^2$ be independent. Then

$$
T = \frac{Z}{\sqrt{W / k}} \sim t_k
$$

has a **Student's t distribution with $k$ degrees of freedom**.

**Density.** For $t \in \mathbb{R}$,

$$
f(t) = \frac{\Gamma\left( \frac{k+1}{2} \right)}{\sqrt{k \pi} \ \Gamma\left( \frac{k}{2} \right)} \left( 1 + \frac{t^2}{k} \right)^{-\frac{k+1}{2}}
$$

**Properties.**

1. **Symmetry.** The density is symmetric about $0$. The mean is $0$ for $k > 1$ and does not exist for $k = 1$.
2. **Variance.** $V[T] = \frac{k}{k-2} > 1$ for $k > 2$.
3. **Heavier tails than $N(0, 1)$.** Extreme values are more probable. For example, $P(|T| > 3)$ is $0.030$ for $k = 5$, but only $0.003$ for $N(0, 1)$.
4. **Limit.** As $k \to \infty$, $t_k$ converges to $N(0, 1)$. $W$ is a sum of $k$ independent squares with mean $1$, so $W / k \to 1$ almost surely by the strong law of large numbers, and only $Z$ stays in the quotient.

![Density of the Student's t distribution for k = 1, 2, 5 and 30, with N(0, 1) as a dashed curve. The tails become lighter as k grows, and for k = 30 the curve is almost equal to N(0, 1)](Attachments/student-t-density.svg)

**Theorem (Student).** For a normal population and $n \ge 2$,

$$
T = \frac{\bar{X}_n - \mu}{S / \sqrt{n}} \sim t_{n-1}
$$

This is the definition with $k = n - 1$, $Z = \frac{\bar{X}_n - \mu}{\sigma / \sqrt{n}}$ and $W = \frac{(n-1) S^2}{\sigma^2}$, which are independent by Fisher's theorem. The unknown $\sigma$ cancels, so $T$ depends only on the data and on $\mu$. This is why the theorem is the basis for inference about $\mu$ when $\sigma$ is unknown.

## 16.6 Fisher-Snedecor F Distribution

The square of a Student's t variable is a quotient of two independent chi-square variables, each divided by its degrees of freedom. The F distribution is the general case of this quotient.

**Definition (F distribution).** Let $U \sim \chi_{d_1}^2$ and $W \sim \chi_{d_2}^2$ be independent. Then

$$
F = \frac{U / d_1}{W / d_2} \sim F_{d_1, d_2}
$$

has a **Fisher-Snedecor F distribution** with $d_1$ degrees of freedom in the numerator and $d_2$ in the denominator.

**Relation with Student's t.** If $T = \frac{Z}{\sqrt{W / k}} \sim t_k$, then

$$
T^2 = \frac{Z^2 / 1}{W / k} \sim F_{1, k} \qquad \text{because} \qquad Z^2 \sim \chi_1^2
$$

**Density.** For $x > 0$,

$$
f(x) = \frac{\Gamma\left( \frac{d_1 + d_2}{2} \right)}{\Gamma\left( \frac{d_1}{2} \right) \Gamma\left( \frac{d_2}{2} \right)} \left( \frac{d_1}{d_2} \right)^{d_1 / 2} x^{\frac{d_1 - 2}{2}} \left( 1 + \frac{d_1}{d_2} x \right)^{-\frac{d_1 + d_2}{2}}
$$

**Properties.**

1. **Shape.** It is continuous, takes only positive values, and is skewed to the right.
2. **Mean.** $E[F] = \frac{d_2}{d_2 - 2}$ for $d_2 > 2$. It does not depend on $d_1$, because $E[U / d_1] = 1$ for every $d_1$ and $U$ is independent of $W$.
3. **Variance.** $V[F] = \frac{2 d_2^2 (d_1 + d_2 - 2)}{d_1 (d_2 - 2)^2 (d_2 - 4)}$ for $d_2 > 4$.
4. **Limit.** As $d_1, d_2 \to \infty$, $F \to 1$ almost surely, because $U / d_1$ and $W / d_2$ both go to $1$, as in section 16.5.

![Density of the F distribution for the degrees of freedom (5, 2), (5, 10), (10, 10) and (30, 30), skewed to the right and more concentrated around 1 as both degrees of freedom grow](Attachments/f-distribution-density.svg)

**Applications.** It is used to compare the variances of two normal populations, in the **analysis of variance (ANOVA)**, and in **multiple linear regression**.
