# 13 Central Limit Theorem

The **Law of Large Numbers** tells us that the sample mean $\bar X_n = \frac{1}{n}\sum_{i=1}^{n} X_i$ of i.i.d. random variables approaches the expected value $\mu$ as $n \to \infty$ (see [12 Law of Large Numbers](12-law-of-large-numbers.md)). The **Central Limit Theorem (CLT)** tells us how the remaining fluctuations around $\mu$ behave: once centered and rescaled, they follow a **standard normal distribution** $N(0, 1)$, regardless of the original distribution of $X_i$.

## 13.1 Classical Central Limit Theorem

**Theorem (Classical Central Limit Theorem).** Let $X_1, X_2, \dots$ be i.i.d. random variables with finite mean $\mu = E[X_i]$ and finite variance $0 \lt \sigma^2 = V[X_i] \lt \infty$, and let $S_n = \sum_{i=1}^{n} X_i$. Then

$$
\frac{1}{\sqrt{n}} \sum_{i=1}^{n} \frac{X_i - \mu}{\sigma} = \frac{S_n - n\mu}{\sigma\sqrt{n}} \xrightarrow{d} N(0, 1) \qquad \text{as } n \to \infty
$$

Dividing numerator and denominator by $n$ gives the same statement for the sample mean $\bar{X}_n = \frac{S_n}{n}$,

$$
\frac{\bar{X}_n - \mu}{\sigma / \sqrt{n}} = \sqrt{n} \frac{\bar{X}_n - \mu}{\sigma} \xrightarrow{d} N(0, 1) \qquad \text{as } n \to \infty
$$

In practice, for large independent samples, this lets us approximate $S_n \approx N(n\mu, n\sigma^2)$ and $\bar{X}_n \approx N\left(\mu, \frac{\sigma^2}{n}\right)$ even when the underlying distribution is discrete, skewed, or otherwise non-normal.

### Intuition

Rewriting the left-hand side makes each piece of the theorem visible:

$$
\underbrace{\frac{1}{n} \sum_{i=1}^{n}}_{\text{average}} \underbrace{\sqrt{n}}_{\text{scale}} \underbrace{\frac{X_i - \mu}{\sigma}}_{\substack{\text{standardized} \\ \text{perturbations}}} \xrightarrow{d} \underbrace{N(0, 1)}_{\text{standard normal}}
$$

- **Standardized perturbations** $\frac{X_i - \mu}{\sigma}$ center each variable at $0$ and scale its variance to $1$ (see [10 Variance, Skewness and Kurtosis](10-variance-skewness-and-kurtosis.md)).
- **Averaging** $\frac{1}{n}\sum_{i=1}^{n}$ lets positive and negative deviations offset one another, concentrating the mean around $0$ with typical error of order $\frac{1}{\sqrt{n}}$.
- **Scaling by $\sqrt{n}$** magnifies those shrinking fluctuations back to variance $1$, the exact scale of the typical oscillations, where the limit neither collapses to $0$ nor blows up.
- **Why the Gaussian emerges.** In terms of the characteristic function (see [12 Law of Large Numbers](12-law-of-large-numbers.md)), taking $n \to \infty$ causes all higher-order terms (skewness, kurtosis, and other shape details) to vanish, leaving only the Gaussian form determined by the variance.

> [!NOTE]
> **Key idea**
>
> The LLN says $\bar{X}_n$ converges to $\mu$. The CLT zooms in by $\sqrt{n}$ and shows that $\sqrt{n}(\bar{X}_n - \mu)$ behaves like $N(0, \sigma^2)$ for any i.i.d. distribution with finite variance.

## 13.2 Lindeberg-Feller Theorem

The classical CLT assumes all variables share the same distribution. The **Lindeberg-Feller theorem** drops that assumption and applies to independent variables with **different distributions**, even distributions that change with $n$ (a **triangular array** $\lbrace X_{nj} : j = 1, \dots, k_n \rbrace$), as long as no single variable dominates the total variance.

**Theorem (Lindeberg-Feller).** For each $n = 1, 2, \dots$, let $\lbrace X_{nj} : j = 1, \dots, k_n \rbrace$ be independent random variables with $k_n \to \infty$ as $n \to \infty$, and total variance

$$
0 < \sigma_n^2 = V\left[\sum_{j=1}^{k_n} X_{nj}\right] = \sum_{j=1}^{k_n} V[X_{nj}] < \infty
$$

If for every $t \gt 0$ the **Lindeberg condition** holds,

$$
\lim_{n \to \infty} \frac{1}{\sigma_n^2} \sum_{j=1}^{k_n} E\left[ |X_{nj} - E[X_{nj}]|^2 \mathbf{1}_{\lbrace |X_{nj} - E[X_{nj}]| \gt t \sigma_n \rbrace} \right] = 0
$$

then

$$
\frac{1}{\sigma_n} \sum_{j=1}^{k_n} (X_{nj} - E[X_{nj}]) \xrightarrow{d} N(0, 1) \qquad \text{as } n \to \infty
$$

### What the Lindeberg Condition Means

Without the indicator $\mathbf 1_{\lbrace |X_{nj} - E[X_{nj}]| \gt t \sigma_n \rbrace}$, the sum is just $\sum_{j=1}^{k_n} V[X_{nj}] = \sigma_n^2$, so the ratio equals $1$. The indicator filters out small fluctuations and keeps only **large deviations** exceeding $t \sigma_n$ (a fixed fraction $t$ of the total standard deviation).

- Requiring that filtered ratio to go to $0$ means that **tail jumps contribute a vanishing share of the total variance** as $n$ grows.
- Equivalently, **no single variable dominates the sum**: the randomness is spread across many individually negligible independent terms.
- In the i.i.d. case ($X_{nj} = X_j$ with variance $\sigma^2$ and $k_n = n$), $\sigma_n = \sigma\sqrt{n} \to \infty$, so the Lindeberg condition holds automatically and the theorem reduces to the classical CLT.

> [!NOTE]
> **Key idea**
>
> Identical distributions are not needed for a normal limit, only **independence** and the **Lindeberg condition**, which ensures the total variance comes from many small contributions rather than a few dominant terms.

## 13.3 Multivariate Central Limit Theorem

Another generalization extends the CLT from single random variables to **random vectors** in $\mathbb{R}^k$ (see [8 Multivariable Distributions](08-multivariable-distributions.md)), using weak convergence for random vectors (see [12 Law of Large Numbers](12-law-of-large-numbers.md)).

**Theorem (Multivariate Central Limit Theorem).** Let $\lbrace X_n \rbrace_{n=1}^{\infty}$ be a sequence of i.i.d. random vectors in $\mathbb{R}^k$ with finite mean vector $\mu = E[X_1] \in \mathbb{R}^k$ and finite covariance matrix $\Sigma = V[X_1] \in \mathbb{R}^{k \times k}$ (see [11 Covariance and Correlation](11-covariance-and-correlation.md)). Then

$$
\frac{1}{\sqrt{n}} \sum_{i=1}^{n} (X_i - \mu) = \sqrt{n} (\bar{X}_n - \mu) \xrightarrow{d} N_k(0, \Sigma) \qquad \text{as } n \to \infty
$$

where $N_k(0, \Sigma)$ denotes the $k$-dimensional multivariate normal distribution with zero mean vector $0 \in \mathbb{R}^k$ and covariance matrix $\Sigma$.

### Intuition and Practical Use

- The observations $X_1, X_2, \dots$ must be i.i.d. vectors, but the $k$ coordinates **inside** each vector $X_i$ do not need to be independent. Their variances sit on the diagonal of $\Sigma$ and their covariances sit off the diagonal.
- In practice, for large $n$, the sample mean vector $\bar X_n = \frac{1}{n}\sum_{i=1}^{n} X_i$ can be approximated by $N_k\left(\mu, \frac{1}{n}\Sigma\right)$.
- When $k = 1$, $\Sigma = \sigma^2$, and dividing by $\sigma$ recovers the classical CLT.

> [!NOTE]
> **Key idea**
>
> Averaging many i.i.d. random vectors produces a joint normal limit whose covariance matrix $\Sigma$ preserves the correlation structure between coordinates.


