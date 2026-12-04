# 6 Distribution Functions

## 6.1 Distribution Functions and Lebesgue-Stieltjes Measures

### 6.1.1 Lebesgue-Stieltjes Measure

A measure $\mu$ on $\mathbb{R}$ is a **Lebesgue-Stieltjes measure** if it has two properties.

- **Finite on bounded sets.** $\mu(I) < \infty$ for every bounded set $I \subset \mathbb{R}$.
- **Complete.** Every subset of a set of measure zero is measurable, that is, it is in the σ-algebra $\Sigma$. If $N \in \Sigma$, $\mu(N) = 0$ and $A \subseteq N$, then $A \in \Sigma$ and $\mu(A) = 0$.

### 6.1.2 Distribution Function of a Lebesgue-Stieltjes Measure

**Theorem.** Let $\mu$ be a Lebesgue-Stieltjes measure on $\mathbb{R}$. Define the function $F : \mathbb{R} \to \mathbb{R}$ by

$$
F(b) - F(a) = \mu((a, b]) \quad \text{for all } a, b \in \mathbb{R} \text{ with } a < b
$$

Then $F$ is a **distribution function** associated with the measure $\mu$. Thus it is equivalent to work with the original measure $\mu$ or with $F$.

The distribution function is also called the **cumulative distribution function** (CDF), because $F(x)$ gives the probability accumulated up to $x$. It is not the probability mass function (PMF) of a discrete distribution or the probability density function (PDF) of a continuous distribution. These are different functions that come from $F$.

As a distribution function, $F$ has the following properties.

**Increasing (non-decreasing)**

$$
x_1 < x_2 \Rightarrow F(x_1) \le F(x_2)
$$

This follows from $F(x_2) - F(x_1) = \mu((x_1, x_2]) \ge 0$. The inequality is not strict, because $\mu((x_1, x_2])$ can be $0$.

Thus the probability that $F$ accumulates from left to right never decreases.

**Right-continuous**

For every $x \in \mathbb{R}$, with $y > x$,

$$
F(x) = \lim_{y \to x^+} F(y)
$$

This follows from $F(y) - F(x) = \mu((x, y])$. When $y$ decreases to $x$, the intervals $(x, y]$ decrease to $\emptyset$. They have finite measure, so the continuity of $\mu$ gives $\mu((x, y]) \to \mu(\emptyset) = 0$.

![A non-decreasing function F with a jump at x. Points y that decrease to x give F(y) → F(x), and points y that increase to x give F(y) → F(x⁻) < F(x)](Attachments/right-continuity.svg)

$F$ can have a jump at $x$. From the left, the intervals $(y, x]$ decrease to $\lbrace x \rbrace$, so $F(y) \to F(x) - \mu(\lbrace x \rbrace)$. If $\mu(\lbrace x \rbrace) > 0$, the left limit is smaller than $F(x)$. Thus $F$ is not always left-continuous, but it always takes the upper value at a jump, which makes it right-continuous.

**Limits at infinity (probability measures only)**

$$
\lim_{x \to -\infty} F(x) = 0 \quad \text{and} \quad \lim_{x \to \infty} F(x) = 1
$$

A general Lebesgue-Stieltjes measure can have $\mu(\mathbb{R}) = \infty$, such as the length $\lambda$, with $F(x) = x$. If $\mu = P$ is a probability measure, then $F(x) = P((-\infty, x])$. When $x \to -\infty$, the sets $(-\infty, x]$ decrease to $\emptyset$, so $F(x) \to P(\emptyset) = 0$. When $x \to \infty$, they increase to $\mathbb{R}$, so $F(x) \to P(\mathbb{R}) = 1$.

Thus $1$ is the maximum probability that $F$ can accumulate.

### 6.1.3 Distribution Function of a Probability Measure

**Theorem.** Every probability measure $P_F$ on $\mathbb{R}$ has an associated distribution function $F$ such that

$$
F(x) = P_F((-\infty, x]) \quad \text{for all } x \in \mathbb{R}
$$

Also, this relation is a **one-to-one correspondence** (a bijection). Each probability measure gives exactly one distribution function, and each function $F$ with the three properties of a distribution function gives exactly one probability measure $P_F$. Thus we can describe a probability measure on $\mathbb{R}$ only with its distribution function.

With $F$, we can calculate the probability of every interval. Let $F(x^-) = \lim_{y \to x^-} F(y)$ be the left limit of $F$ at $x$. The sets $(-\infty, y]$ increase to $(-\infty, x)$ when $y$ increases to $x$, so $F(x^-) = P((-\infty, x))$. For $a < b$, the properties follow.

**Right tail**

$$
P((x, \infty)) = P((-\infty, x]^c) = 1 - P((-\infty, x]) = 1 - F(x)
$$

**Interval open on the left, closed on the right**

$$
P((a, b]) = P((-\infty, b]) - P((-\infty, a]) = F(b) - F(a)
$$

**Open interval**

$$
P((a, b)) = P((-\infty, b)) - P((-\infty, a]) = F(b^-) - F(a)
$$

**Closed interval**

$$
P([a, b]) = P((-\infty, b]) - P((-\infty, a)) = F(b) - F(a^-)
$$

**Interval closed on the left, open on the right**

$$
P([a, b)) = P((-\infty, b)) - P((-\infty, a)) = F(b^-) - F(a^-)
$$

In each case, a closed end at $b$ uses $F(b)$ and an open end uses $F(b^-)$. A closed end at $a$ uses $F(a^-)$ and an open end uses $F(a)$. If $F$ is continuous, then $F(x^-) = F(x)$ and the four intervals have the same probability.

### 6.1.4 Mixture of Distribution Functions

**Definition.** Let $F_1, F_2, \dots, F_n$ be distribution functions and let $\alpha_1, \alpha_2, \dots, \alpha_n > 0$ with $\alpha_1 + \alpha_2 + \dots + \alpha_n = 1$. Then

$$
\alpha_1 F_1 + \alpha_2 F_2 + \dots + \alpha_n F_n
$$

is also a distribution function, called a **mixture** of $F_1, F_2, \dots, F_n$.

The mixture has the three properties of a distribution function. A sum of non-decreasing functions with positive weights is non-decreasing, and a finite sum of right-continuous functions is right-continuous. At $-\infty$ every $F_i$ goes to $0$, so the mixture goes to $0$. At $\infty$ every $F_i$ goes to $1$, so the mixture goes to $\alpha_1 + \alpha_2 + \dots + \alpha_n = 1$.

## 6.2 Types of Distribution Functions

A distribution function increases from $0$ to $1$ with two main patterns.

- **Increase by jumps.** $F$ jumps on a set of points that is at most countable.
- **Continuous increase.** $F$ increases continuously on intervals that are subsets of its support.

The set of jumps is at most countable because a jump at $x$ has size $P(\lbrace x \rbrace) > 0$ and the total probability is $1$. Thus fewer than $n$ jumps have a size larger than $1/n$, and the jumps are a countable union of finite sets.

### 6.2.1 Decomposition of Distribution Functions

**Theorem (decomposition of distribution functions).** Let $F$ be a distribution function and let $D$ be the set of the points of discontinuity of $F$. Then $D$ is at most countable, and there is a unique decomposition

$$
F = F_d + F_c
$$

where $F_d$ is a discrete function, which increases only by jumps, and $F_c$ is a continuous function.

The discrete part adds the jumps of $F$ at the points of $D$ up to $x$, and the continuous part is the remainder.

$$
F_d(x) = \sum_{x_i \in D, \ x_i \le x} \left( F(x_i) - F(x_i^-) \right), \qquad F_c = F - F_d
$$

The continuous part is not always absolutely continuous. For example, the Cantor function is continuous, but it increases only on the Cantor set, which has length $0$. A finer decomposition writes $F_c$ as the sum of an absolutely continuous part and a singular continuous part.

In fact, $F$ is a mixture of two distribution functions.

$$
F = \alpha F_d^{\ast} + (1 - \alpha) F_c^{\ast}
$$

where

$$
F_d^{\ast} = \frac{F_d}{F_d(\infty)}, \qquad F_c^{\ast} = \frac{F_c}{F_c(\infty)}, \qquad \alpha = F_d(\infty), \qquad 1 - \alpha = F_c(\infty)
$$

Thus $F_d^{\ast}$ and $F_c^{\ast}$ are the normalizations of the discrete part and of the continuous part, so that each one goes to $1$ at $\infty$. The weight $\alpha$ is the total size of the jumps, and $1 - \alpha$ is the probability that the continuous part accumulates. If $\alpha = 0$, then $F$ is continuous, and if $\alpha = 1$, then $F$ is discrete, so only one part is necessary.

### 6.2.2 Discrete Distribution Function

**Definition (discrete distribution function).** A distribution function $F$ is **discrete** if it is concentrated on a finite or countable set $D = \lbrace x_n \mid n \in I \rbrace$, that is, $P(D) = 1$. In this case, the function

$$
P(x_n) = F(x_n) - F(x_n^-)
$$

which gives a probability to each value $x_n \in D$, is the **probability mass function** (PMF), and

$$
F(x) = \sum_{x_n \le x} P(x_n)
$$

Each $P(x_n)$ is the size of the jump of $F$ at $x_n$, so $F$ is a step function that increases only at the points of $D$. Thus $F = F_d$ in the decomposition of $F$, with $\alpha = 1$, and $\sum_{n \in I} P(x_n) = 1$.

### 6.2.3 Absolutely Continuous Distribution Function

**Definition (absolutely continuous distribution function).** A distribution function $F$ is **absolutely continuous** if there is an integrable function $f \ge 0$ such that

$$
F(x) = \int_{-\infty}^{x} f(t) \ dt \quad \text{for all } x \in \mathbb{R}
$$

In this case, $f$ is the **probability density function** (PDF), and

$$
\int_{-\infty}^{\infty} f(t) \ dt = 1
$$

For an interval $(a, b]$, the integral form of $F$ gives the probability as the area under $f$ between $a$ and $b$.

$$
P((a, b]) = F(b) - F(a) = \int_{-\infty}^{b} f(t) \ dt - \int_{-\infty}^{a} f(t) \ dt = \int_{a}^{b} f(t) \ dt
$$

At each point $x$ where $f$ is continuous, $f(x) = F'(x)$. Thus the PDF is the derivative of the CDF, and the CDF is the integral of the PDF.

$F$ has no jumps, so each point has probability $P(\lbrace x \rbrace) = F(x) - F(x^-) = 0$. Thus $F = F_c$ in the decomposition of $F$, with $\alpha = 0$, and the four intervals with ends $a < b$ have the same probability.

$$
P((a, b]) = P((a, b)) = P([a, b]) = P([a, b)) = \int_{a}^{b} f(t) \ dt
$$

The value $f(x)$ is a density, not a probability, so it can be larger than $1$. For example, the uniform distribution on $[0, 1/2]$ has $f(x) = 2$ on that interval. A probability comes only from the integral of $f$ over a set.

The name "continuous distribution" usually means an absolutely continuous one, but a continuous $F$, such as the Cantor function, can have no density.

## 6.3 Essential Probability Distributions

In the table, the PMF and the PDF are $0$ outside the given values of $k$ or $x$.

| Name | PMF / PDF | Type | Mean | Variance | Mode | MGF |
| --- | --- | --- | --- | --- | --- | --- |
| Bernoulli $(p)$ | $P(k) = p^k (1-p)^{1-k}, \ k \in \lbrace 0, 1 \rbrace$ | Discrete | $p$ | $p(1-p)$ | $0$ if $p < \frac{1}{2}$, $1$ if $p > \frac{1}{2}$ | $1 - p + p e^t$ |
| Binomial $(n, p)$ | $P(k) = \binom{n}{k} p^k (1-p)^{n-k}, \ k = 0, 1, \dots, n$ | Discrete | $np$ | $np(1-p)$ | $\lfloor (n+1) p \rfloor$ | $(1 - p + p e^t)^n$ |
| Hypergeometric $(N, K, n)$ | $P(k) = \frac{\binom{K}{k} \binom{N-K}{n-k}}{\binom{N}{n}}, \ k = \max(0, n+K-N), \dots, \min(n, K)$ | Discrete | $n \frac{K}{N}$ | $n \frac{K}{N} \frac{N-K}{N} \frac{N-n}{N-1}$ | $\left\lfloor \frac{(n+1)(K+1)}{N+2} \right\rfloor$ | No closed form |
| Geometric $(p)$ | $P(k) = (1-p)^{k-1} p, \ k = 1, 2, \dots$ | Discrete | $\frac{1}{p}$ | $\frac{1-p}{p^2}$ | $1$ | $\frac{p e^t}{1 - (1-p) e^t}, \ t < -\ln(1-p)$ |
| Negative binomial $(r, p)$ | $P(k) = \binom{k-1}{r-1} p^r (1-p)^{k-r}, \ k = r, r+1, \dots$ | Discrete | $\frac{r}{p}$ | $\frac{r(1-p)}{p^2}$ | $\left\lfloor \frac{r-1}{p} \right\rfloor + 1$ | $\left( \frac{p e^t}{1 - (1-p) e^t} \right)^r, \ t < -\ln(1-p)$ |
| Poisson $(\lambda)$ | $P(k) = \frac{\lambda^k e^{-\lambda}}{k!}, \ k = 0, 1, 2, \dots$ | Discrete | $\lambda$ | $\lambda$ | $\lfloor \lambda \rfloor$ | $e^{\lambda (e^t - 1)}$ |
| Discrete uniform $(a, b)$ | $P(k) = \frac{1}{n}, \ k = a, a+1, \dots, b$ | Discrete | $\frac{a+b}{2}$ | $\frac{n^2 - 1}{12}$ | Every $k \in \lbrace a, \dots, b \rbrace$ | $\frac{e^{at} - e^{(b+1)t}}{n (1 - e^t)}, \ t \neq 0$ |
| Continuous uniform $(a, b)$ | $f(x) = \frac{1}{b-a}, \ x \in [a, b]$ | Continuous | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ | Every $x \in [a, b]$ | $\frac{e^{tb} - e^{ta}}{t (b-a)}, \ t \neq 0$ |
| Exponential $(\lambda)$ | $f(x) = \lambda e^{-\lambda x}, \ x \ge 0$ | Continuous | $\frac{1}{\lambda}$ | $\frac{1}{\lambda^2}$ | $0$ | $\frac{\lambda}{\lambda - t}, \ t < \lambda$ |
| Gamma $(\alpha, \lambda)$ | $f(x) = \frac{\lambda^\alpha x^{\alpha-1} e^{-\lambda x}}{\Gamma(\alpha)}, \ x > 0$ | Continuous | $\frac{\alpha}{\lambda}$ | $\frac{\alpha}{\lambda^2}$ | $\frac{\alpha-1}{\lambda}, \ \alpha \ge 1$ | $\left( \frac{\lambda}{\lambda - t} \right)^\alpha, \ t < \lambda$ |
| Weibull $(k, \theta)$ | $f(x) = \frac{k}{\theta} \left( \frac{x}{\theta} \right)^{k-1} e^{-\left( \frac{x}{\theta} \right)^k}, \ x \ge 0$ | Continuous | $\theta \Gamma\left( 1 + \frac{1}{k} \right)$ | $\theta^2 \left( \Gamma\left( 1 + \frac{2}{k} \right) - \Gamma\left( 1 + \frac{1}{k} \right)^2 \right)$ | $\theta \left( \frac{k-1}{k} \right)^{\frac{1}{k}}, \ k > 1$ | No closed form |
| Beta $(\alpha, \beta)$ | $f(x) = \frac{x^{\alpha-1} (1-x)^{\beta-1}}{B(\alpha, \beta)}, \ x \in (0, 1)$ | Continuous | $\frac{\alpha}{\alpha+\beta}$ | $\frac{\alpha \beta}{(\alpha+\beta)^2 (\alpha+\beta+1)}$ | $\frac{\alpha-1}{\alpha+\beta-2}, \ \alpha, \beta > 1$ | ${}_1F_1(\alpha; \alpha+\beta; t)$ |
| Normal $(\mu, \sigma^2)$ | $f(x) = \frac{1}{\sigma \sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}, \ x \in \mathbb{R}$ | Continuous | $\mu$ | $\sigma^2$ | $\mu$ | $e^{\mu t + \frac{\sigma^2 t^2}{2}}$ |
| Lognormal $(\mu, \sigma^2)$ | $f(x) = \frac{1}{x \sigma \sqrt{2\pi}} e^{-\frac{(\ln x - \mu)^2}{2\sigma^2}}, \ x > 0$ | Continuous | $e^{\mu + \frac{\sigma^2}{2}}$ | $(e^{\sigma^2} - 1) e^{2\mu + \sigma^2}$ | $e^{\mu - \sigma^2}$ | Does not exist |
| Laplace $(\mu, b)$ | $f(x) = \frac{1}{2b} e^{-\frac{\lvert x - \mu \rvert}{b}}, \ x \in \mathbb{R}$ | Continuous | $\mu$ | $2b^2$ | $\mu$ | $\frac{e^{\mu t}}{1 - b^2 t^2}, \ \lvert t \rvert < \frac{1}{b}$ |
| Cauchy $(x_0, \gamma)$ | $f(x) = \frac{1}{\pi \gamma \left( 1 + \left( \frac{x - x_0}{\gamma} \right)^2 \right)}, \ x \in \mathbb{R}$ | Continuous | Does not exist | Does not exist | $x_0$ | Does not exist |

The **mode** is the value of $k$ or $x$ where the PMF or the PDF has its maximum. Some distributions have more than one mode or no single mode.

- **Bernoulli.** If $p = \frac{1}{2}$, then $0$ and $1$ are both modes.
- **Binomial, hypergeometric and Poisson.** If $(n+1) p$, $\frac{(n+1)(K+1)}{N+2}$ or $\lambda$ is an integer, then this value minus $1$ is also a mode.
- **Negative binomial.** If $r > 1$, $p < 1$ and $\frac{r-1}{p}$ is an integer, then $\frac{r-1}{p}$ is also a mode.
- **Discrete and continuous uniform.** The PMF or the PDF is constant, so every $k \in \lbrace a, \dots, b \rbrace$ or every $x \in [a, b]$ is a mode.
- **Gamma, Weibull and beta.** If $\alpha < 1$ for the gamma, $k \le 1$ for the Weibull, or $\alpha \le 1$ or $\beta \le 1$ for the beta, the formula does not apply, because the maximum of the PDF is at an end of the interval or the PDF is not bounded.

The **moment generating function** (MGF) is $M(t) = E[e^{tX}]$, for the values of $t$ where this expectation is finite. Its derivatives at $t = 0$ give the moments, with $M'(0) = E[X]$ and $M''(0) = E[X^2]$. For the two uniform distributions, $M(0) = 1$. For the hypergeometric distribution, the MGF has no simple closed form, but it is the finite sum $\sum_k P(k) e^{tk}$. For the Cauchy distribution, $E[e^{tX}] = \infty$ for every $t \neq 0$, so the MGF does not exist. For the lognormal distribution, $E[e^{tX}] = \infty$ for every $t > 0$, so the MGF does not exist, although all the moments $E[X^n] = e^{n\mu + \frac{n^2 \sigma^2}{2}}$ exist. For the Weibull distribution, the MGF has no closed form. If $k \ge 1$, it is the series $\sum_{n=0}^{\infty} \frac{(\theta t)^n}{n!} \Gamma\left( 1 + \frac{n}{k} \right)$, and if $k < 1$, it does not exist, because $E[e^{tX}] = \infty$ for every $t > 0$. For the beta distribution, the MGF is the confluent hypergeometric function.

$$
{}_1F_1(\alpha; \alpha+\beta; t) = 1 + \sum_{k=1}^{\infty} \left( \prod_{r=0}^{k-1} \frac{\alpha+r}{\alpha+\beta+r} \right) \frac{t^k}{k!}
$$

The parameters and the meaning of each distribution follow.

- **Bernoulli.** One trial gives a success ($k = 1$) with probability $p \in [0, 1]$ and a failure ($k = 0$) with probability $1 - p$.
- **Binomial.** The number of successes $k$ in $n$ independent Bernoulli trials with the same $p$, so $k$ goes from $0$ to $n$. A sequence with $k$ successes and $n - k$ failures has the probability $p^k (1-p)^{n-k}$, and $\binom{n}{k}$ counts the sequences of this type, because it is the number of ways to put the $k$ successes in the $n$ trials. For example, with $n = 3$ and $k = 2$, the sequences are SSF, SFS and FSS, so $P(2) = 3 p^2 (1-p)$.
- **Hypergeometric.** The number of successes in $n$ draws without replacement from a population of $N$ elements, with $K$ successes in the population. If $N$ is large compared with $n$, it is approximately the binomial distribution with $p = \frac{K}{N}$.
- **Geometric.** The number of independent Bernoulli trials until the first success, with $p \in (0, 1]$. Another convention counts the failures before the first success, with $k = 0, 1, 2, \dots$, mean $\frac{1-p}{p}$ and the same variance.
- **Negative binomial.** The number of independent Bernoulli trials until the $r$-th success, with $r = 1, 2, \dots$ and $p \in (0, 1]$. The last trial is the $r$-th success, so $\binom{k-1}{r-1}$ counts the ways to put the other $r - 1$ successes in the first $k - 1$ trials. It is the sum of $r$ independent geometric variables with the same $p$, and with $r = 1$, it is the geometric distribution. Another convention counts the failures before the $r$-th success, with $P(k) = \binom{k+r-1}{k} p^r (1-p)^k$ for $k = 0, 1, 2, \dots$, mean $\frac{r(1-p)}{p}$ and the same variance.
- **Poisson.** The number of events in a fixed interval, when the events occur independently at a mean rate $\lambda > 0$. It is the limit of the binomial distribution when $n \to \infty$ and $p \to 0$ with $np = \lambda$.
- **Discrete uniform.** The $n = b - a + 1$ integers $a, a+1, \dots, b$, with $a \le b$, have the same probability. For example, a fair die has $a = 1$ and $b = 6$.
- **Continuous uniform.** The density is constant on $[a, b]$ with $a < b$, so the probability of an interval in $[a, b]$ is proportional to its length.
- **Exponential.** The waiting time until the first event, when the events occur independently at a mean rate $\lambda > 0$. Its CDF is $F(x) = 1 - e^{-\lambda x}$ for $x \ge 0$.
- **Gamma.** The shape is $\alpha > 0$ and the rate is $\lambda > 0$, with the gamma function $\Gamma(\alpha) = \int_{0}^{\infty} t^{\alpha-1} e^{-t} \ dt$. If $\alpha$ is an integer, it is the waiting time until the $\alpha$-th event, which is the sum of $\alpha$ independent exponential times. With $\alpha = 1$, it is the exponential distribution. Another convention uses the scale $\theta = \frac{1}{\lambda}$, with mean $\alpha \theta$ and variance $\alpha \theta^2$.
- **Weibull.** The shape is $k > 0$ and the scale is $\theta > 0$, with the CDF $F(x) = 1 - e^{-\left( \frac{x}{\theta} \right)^k}$ for $x \ge 0$. With $k = 1$, it is the exponential distribution with rate $\frac{1}{\theta}$. It gives a model for lifetimes, with a failure rate that decreases if $k < 1$ and increases if $k > 1$.
- **Beta.** The two shapes are $\alpha > 0$ and $\beta > 0$, with the beta function $B(\alpha, \beta) = \int_{0}^{1} t^{\alpha-1} (1-t)^{\beta-1} \ dt = \frac{\Gamma(\alpha) \Gamma(\beta)}{\Gamma(\alpha+\beta)}$. It gives a model for a probability or a proportion, because its values are in $(0, 1)$. With $\alpha = \beta = 1$, it is the uniform distribution on $[0, 1]$.
- **Normal.** The bell curve with center $\mu \in \mathbb{R}$ and spread $\sigma > 0$. The standard normal distribution has $\mu = 0$ and $\sigma = 1$.
- **Lognormal.** $X = e^Y$ with $Y$ normal $(\mu, \sigma^2)$, so $\ln X$ is normal, and $\mu$ and $\sigma^2$ are the mean and the variance of $\ln X$, not of $X$. It gives a model for positive quantities that are the product of many independent factors, such as the price of a stock.
- **Laplace.** The center is $\mu \in \mathbb{R}$ and the scale is $b > 0$. It is the difference of two independent exponential times with rate $\frac{1}{b}$, so it has a sharper peak and heavier tails than the normal distribution.
- **Cauchy.** The center is $x_0 \in \mathbb{R}$ and the scale is $\gamma > 0$, which is the half width of the PDF at half of its maximum. Its tails are so heavy that $\int_{-\infty}^{\infty} \lvert x \rvert f(x) \ dx = \infty$, so the mean, the variance and the MGF do not exist. The ratio of two independent standard normal variables has the Cauchy $(0, 1)$ distribution.

## 6.4 Singular Distributions

Not every distribution function is the sum of a discrete (atomic) part and an absolutely continuous part. Some distributions are mixtures with a third part that has two properties.

- **Continuous, but not absolutely continuous.** There is no function $f$ such that $F(x) = \int_{-\infty}^{x} f(t) \ dt$ for all $x \in \mathbb{R}$.
- **Concentrated on a set of measure zero.** All of its probability is on a set $N$ with Lebesgue measure $\lambda(N) = 0$.

These distributions are **singular distributions**. The second property gives the first one. If a density $f$ existed, then $P(N) = \int_N f(t) \ dt = 0$, because $\lambda(N) = 0$, but $P(N) = 1$.

A singular $F$ has no jumps, so each point has probability $0$, as for an absolutely continuous $F$. But its probability is on a set of length $0$, as for a discrete $F$. Thus $F$ is neither discrete nor absolutely continuous.

The Cantor function of the decomposition in 6.2.1 is a singular distribution function. It increases from $0$ to $1$ only on the Cantor set, which has length $0$, and $F'(x) = 0$ at almost every $x$. Thus the integral of $F'$ is $0$, not $1$, and $F'$ is not a density.

With the singular part, the decomposition of 6.2.1 has three parts.

$$
F = F_d + F_{ac} + F_s
$$

Here $F_d$ is discrete, $F_{ac}$ is absolutely continuous and $F_s$ is singular, so the continuous part is $F_c = F_{ac} + F_s$. Each part can be $0$.
