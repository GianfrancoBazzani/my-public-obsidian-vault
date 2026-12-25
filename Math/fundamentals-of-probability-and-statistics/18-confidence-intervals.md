# 18 Confidence Intervals

The sampling distribution of a statistic $T$ is often concentrated around a population parameter $\theta$, as that of $\bar{X}_n$ around $\mu$ (see [16 Sampling Distributions of the Mean and Variance](16-mean-and-variance-sample-distributions.md)). The value of $T$ in one sample is thus usually **near** $\theta$.

We can use this in the opposite direction. The observed value of $T$ and its sampling distribution give a range of plausible values for the unknown $\theta$. This method is called **confidence estimation**, or **estimation by confidence intervals**.

## 18.1 The Parametric Statistical Problem

The distribution of the population belongs to a **parametric family** (see [15 Introduction to Statistical Inference](15-introduction-to-statistic-inference.md)), and we take a simple random sample $X$ from it.

$$
\mathcal{F} = \lbrace F_\theta \mid \theta \in \Theta \subseteq \mathbb{R}^k \rbrace \qquad \text{and} \qquad X = (X_1, X_2, \dots, X_n) \ \text{ i.i.d. with } X_i \sim F_\theta
$$

Before the data, we only know that $\theta \in \Theta$. Confidence estimation uses $T(X)$ to select a subset $\Theta_c \subseteq \Theta$ that contains the true $\theta$ **with a small margin of error**.

$$
\theta \in \Theta \xrightarrow[T(X)]{\text{confidence interval}} \theta \in \Theta_c(T(X))
$$

## 18.2 Definition of Confidence Interval

We want to estimate $g(\theta)$, a real-valued **function of the parameter**. It can be $\theta$ itself, one of its components, such as $g(\mu, \sigma) = \mu$, or a transformation. For example, $g(\mu, \sigma) = \mu^2 + (\sigma - 1)^2$ measures the squared deviation from a standardized distribution, which has $\mu = 0$ and $\sigma = 1$.

**Definition (confidence interval).** Let $\alpha \in (0, 1)$, and let $T_1 \le T_2$ be two statistics such that, for every $\theta \in \Theta$,

$$
P_\theta\left( T_1(X_1, \dots, X_n) \le g(\theta) \le T_2(X_1, \dots, X_n) \right) \ge 1 - \alpha
$$

Then, for any observed sample $(x_1, x_2, \dots, x_n)$, the interval

$$
[T_1(x_1, \dots, x_n), \ T_2(x_1, \dots, x_n)]
$$

is a **confidence interval for $g(\theta)$ with confidence level $1 - \alpha$**.

Here $P_\theta$ is the probability when the true parameter is $\theta$. We do not know $\theta$, so the condition must be true for all its possible values. The number $\alpha$ is the maximum probability that the interval does not contain $g(\theta)$, so $\alpha = 0.05$ gives a level of $0.95$.

**Observations.**

1. **Exact level.** If the distributions of $T_1$ and $T_2$ are **continuous** and permit it, we use $= 1 - \alpha$. For **discrete** variables this can be impossible, because the probability changes in steps, so it must exceed $1 - \alpha$ by as little as possible.
2. **Shortest interval.** An interval with level $0.99$ also has every lower level, such as $0.95$. But a wide interval is less precise, so we look for the **shortest** one with the level that we need.
3. **Type of sample.** A simple random sample is not necessary if we know the joint distribution of the sample. The i.i.d. assumption makes it simpler, because it is then the product of the marginals $F_\theta$.

## 18.3 Interpretation of the Confidence Level

The probability in the definition refers to the **random sample**, not to the parameter, which is a fixed number.

- **Before the data**, $T_1$ and $T_2$ are random variables, so $[T_1, T_2]$ is a **random region** that contains $g(\theta)$ with probability at least $1 - \alpha$.
- **After the data**, the limits are two numbers. The interval contains $g(\theta)$ or it does not, so it makes **no sense to assign a probability** to it.

**Frequentist interpretation.** For observed data, the level describes the method, not one interval. We repeat the experiment $N$ times independently, always with sample size $n$. Repetition $k$ gives the interval $[T_1^{(k)}, T_2^{(k)}]$, and $I_k$ is $1$ if it contains $g(\theta)$ and $0$ if not.

$$
I_k = \mathbf{1}_{[T_1^{(k)}, T_2^{(k)}]}(g(\theta)) \qquad \text{i.i.d. with} \qquad E[I_k] = P_\theta\left( T_1 \le g(\theta) \le T_2 \right) = p \ge 1 - \alpha
$$

By the **strong law of large numbers** (see [12 Law of Large Numbers](12-law-of-large-numbers.md)), the relative frequency of the intervals that contain $g(\theta)$ converges to $p$.

$$
\frac{\text{number of intervals that contain } g(\theta)}{N} = \frac{1}{N} \sum_{k=1}^{N} I_k \xrightarrow{\text{a.s.}} p \ge 1 - \alpha \qquad \text{as } N \to \infty
$$

> [!WARNING]
> **A frequent error**
>
> Suppose that the data give $[1.2, 3.4]$ with level $0.95$. This does not mean that $g(\theta)$ is in $[1.2, 3.4]$ with probability $0.95$. It means that, in the long run, at least 95% of the intervals from this method contain $g(\theta)$, but we do not know if this one does.

## 18.4 Confidence Region

To estimate several parameters at the same time, such as $\theta = (\mu, \sigma^2)$, we replace the interval with a more general subset. Now $g(\theta)$ can be a vector, and $g(\Theta)$ is the set of all its possible values.

**Definition (confidence region).** Let $S(x_1, \dots, x_n) \subseteq g(\Theta)$ be a subset that depends on the sample, such that

$$
P_\theta\left( g(\theta) \in S(X_1, \dots, X_n) \right) \ge 1 - \alpha \qquad \text{for every } \theta \in \Theta
$$

Then, for any observed sample, $S(x_1, \dots, x_n)$ is a **confidence region for $g(\theta)$ with confidence level $1 - \alpha$**.

If $g(\theta) = \theta$, the region is the $\Theta_c \subseteq \Theta$ of section 18.1. A confidence interval is the case $S = [T_1, T_2]$. As for intervals, the probability must be exactly $1 - \alpha$, or as near above it as possible.

## 18.5 Confidence Bounds

Sometimes we need only one limit for a real-valued $g(\theta)$, such as a minimum for the mean return of an asset or a maximum for its variance. A confidence interval usually divides the error probability $\alpha$ between the two ends of the distribution, and a **confidence bound** puts all of it at one end.

**Definition (confidence bounds).** The observed value of a statistic is a bound **for $g(\theta)$ with confidence level $1 - \alpha$** if, for every $\theta \in \Theta$, it satisfies the applicable condition.

- **Lower confidence bound** $T_1$, with the interval $[T_1, \infty)$

$$
P_\theta\left( T_1(X_1, \dots, X_n) \le g(\theta) \right) \ge 1 - \alpha
$$

- **Upper confidence bound** $T_2$, with the interval $(-\infty, T_2]$

$$
P_\theta\left( g(\theta) \le T_2(X_1, \dots, X_n) \right) \ge 1 - \alpha
$$

These intervals with one infinite end are called **one-sided**.

## 18.6 Pivotal Quantity Method

The definition does not tell us how to find $T_1$ and $T_2$. This method uses a **pivotal quantity**, which contains $\theta$ but has a distribution that does not depend on $\theta$. We can thus calculate its probabilities without knowing $\theta$.

**Step 1. Identify a pivotal quantity.** Find a function $T(X; \theta)$ of the sample $X = (X_1, X_2, \dots, X_n)$ and $\theta$ whose sampling distribution is **independent of $\theta$**.

**Step 2. Find the critical constants.** For the level $1 - \alpha$, find $c_1$ and $c_2$ such that

$$
P_\theta\left( c_1 \le T(X; \theta) \le c_2 \right) \ge 1 - \alpha
$$

We can use the **quantiles** of order $\alpha_1$ and $1 - \alpha_2$, with $\alpha_1 + \alpha_2 = \alpha$ (see [7 Random Variables](07-random-variables.md)). The usual choice is $\alpha_1 = \alpha_2 = \frac{\alpha}{2}$.

**Step 3. Solve for $g(\theta)$.** The method is useful only if we can do this step.

$$
c_1 \le T(X; \theta) \ \Longleftrightarrow \ g(\theta) \le T_2(X) \qquad \text{and} \qquad T(X; \theta) \le c_2 \ \Longleftrightarrow \ T_1(X) \le g(\theta)
$$

Here $c_1$ gives the upper limit, because $T$ decreases when $g(\theta)$ increases. If $T$ increases with $g(\theta)$, then $c_1$ gives the lower limit.

**Step 4. Get the limits.** The conditions are equivalent, so $P_\theta\left( T_1(X) \le g(\theta) \le T_2(X) \right) \ge 1 - \alpha$.

**Step 5. Construct the interval.** For the observed sample $x = (x_1, x_2, \dots, x_n)$, it is $[T_1(x), T_2(x)]$.

> [!NOTE]
> **A pivotal quantity is not a statistic**
>
> It contains the unknown $\theta$, so we cannot calculate it from the data alone. The limits $T_1$ and $T_2$ do not contain $\theta$, so they are statistics.

## 18.7 Example for the Mean with Known Variance

We take a simple random sample from a population $N(\mu, \sigma^2)$, with **known** $\sigma$ and **unknown** $\theta = \mu$. The level is $0.95$, so $\alpha = 0.05$.

**Step 1. Pivotal quantity.** The standardized sample mean has the same distribution for every $\mu$ (see [16 Sampling Distributions of the Mean and Variance](16-mean-and-variance-sample-distributions.md)).

$$
T = \frac{\bar{X}_n - \mu}{\sigma / \sqrt{n}} \sim N(0, 1)
$$

**Step 2. Critical constants.** $N(0, 1)$ is continuous, so we can get exactly $P_\mu(c_1 \le T \le c_2) = 0.95$. It is also symmetric, so we leave $\frac{\alpha}{2} = 0.025$ at each end. If $\Phi$ is its distribution function, then

$$
c_2 = \Phi^{-1}\left( 1 - \frac{\alpha}{2} \right) = \Phi^{-1}(0.975) \approx 1.96 \qquad \text{and} \qquad c_1 = -c_2 \approx -1.96
$$

**Step 3. Solve for $\mu$.** The change of sign of $\mu$ inverts the inequalities.

$$
-1.96 \le \frac{\bar{X}_n - \mu}{\sigma / \sqrt{n}} \le 1.96 \quad \Longleftrightarrow \quad \bar{X}_n - 1.96 \frac{\sigma}{\sqrt{n}} \le \mu \le \bar{X}_n + 1.96 \frac{\sigma}{\sqrt{n}}
$$

**Steps 4 and 5. Limits and interval.** The two ends are $T_1$ and $T_2$. For an observed mean $\bar{x}_n$, the confidence interval for $\mu$ with level $0.95$ is

$$
\left[ \bar{x}_n - 1.96 \frac{\sigma}{\sqrt{n}}, \ \bar{x}_n + 1.96 \frac{\sigma}{\sqrt{n}} \right]
$$

## 18.8 Length of the Interval

In the example of section 18.7, the length is $(c_2 - c_1) \frac{\sigma}{\sqrt{n}}$. A shorter interval is more precise.

**Confidence against precision.** A higher level gives a longer interval. These are the usual levels, with $c_1 = -c_2$.

| Level $1 - \alpha$ | $c_2 = \Phi^{-1}(1 - \alpha / 2)$ | Length |
|---|---|---|
| $0.90$ | $1.64$ | $3.29 \ \sigma / \sqrt{n}$ |
| $0.95$ | $1.96$ | $3.92 \ \sigma / \sqrt{n}$ |
| $0.975$ | $2.24$ | $4.48 \ \sigma / \sqrt{n}$ |
| $0.99$ | $2.58$ | $5.15 \ \sigma / \sqrt{n}$ |

To get more precision with the same level, we need a larger sample. To divide the length by $2$, it must be $4$ times larger.

**Asymmetric intervals.** We can also divide $\alpha = 0.05$ into two different parts, such as $\alpha_1 = 0.041$ and $\alpha_2 = 0.009$.

$$
c_1 = \Phi^{-1}(0.041) \approx -1.74 \qquad \text{and} \qquad c_2 = \Phi^{-1}(1 - 0.009) \approx 2.37
$$

The level is also $0.95$, but the length is $(1.74 + 2.37) \frac{\sigma}{\sqrt{n}} = 4.11 \frac{\sigma}{\sqrt{n}}$, which is more than $3.92 \frac{\sigma}{\sqrt{n}}$. This interval is thus **inefficient**, because it is longer with the same risk of error.

**Minimum length.** For a given level, the symmetric choice $c_1 = -c_2$ gives the shortest interval if the density of the pivotal quantity is symmetric about $0$ and decreases on both sides, as for $N(0, 1)$ and Student's t. The chi-square distribution is not symmetric, so equal probabilities at the two ends do not give the minimum length.

## 18.9 Neyman's Method

**Neyman's method** does not need a pivotal quantity. It uses a statistic $T$ whose distribution can depend on $\theta$, so the critical limits are functions of $\theta$ and not constants. The interval contains the values of $\theta$ that are compatible with the observed value of $T$.

**Step 1. Choose a statistic.** Take a one-dimensional statistic $T = T(X_1, X_2, \dots, X_n)$ that summarizes the information about $\theta$.

**Step 2. Find the limits.** For the level $1 - \alpha$ and for each $\theta \in \Theta$, find $c_1(\theta) \lt c_2(\theta)$ such that

$$
P_\theta\left( T < c_1(\theta) \right) \le \alpha_1 \qquad \text{and} \qquad P_\theta\left( T > c_2(\theta) \right) \le \alpha_2 \qquad \text{with} \qquad \alpha_1 + \alpha_2 = \alpha
$$

If $T$ is **continuous**, the limits can be the quantiles of its distribution function $F_{T, \theta}(t) := P_\theta(T \le t)$.

$$
c_1(\theta) = F_{T, \theta}^{-1}(\alpha_1) \qquad \text{and} \qquad c_2(\theta) = F_{T, \theta}^{-1}(1 - \alpha_2)
$$

**Step 3. Join the two conditions.** The probability outside the limits is at most $\alpha$, so $P_\theta\left( c_1(\theta) \le T \le c_2(\theta) \right) \ge 1 - \alpha$.

**Step 4. Invert the limits.** If $c_1$ and $c_2$ are **strictly increasing** functions of $\theta$, they have inverses, and we define

$$
\theta_1(t) := c_2^{-1}(t) \qquad \text{and} \qquad \theta_2(t) := c_1^{-1}(t)
$$

If they are strictly decreasing, then $\theta_1 = c_1^{-1}$ and $\theta_2 = c_2^{-1}$.

**Step 5. Get the interval.** For the observed value $t = T(x_1, x_2, \dots, x_n)$, the confidence interval for $\theta$ with level $1 - \alpha$ is $[\theta_1(t), \theta_2(t)]$.

**Why it works.** $c_1(\theta) \le T$ is equivalent to $\theta \le \theta_2(T)$, and $T \le c_2(\theta)$ is equivalent to $\theta_1(T) \le \theta$. Thus

$$
P_\theta\left( \theta_1(T) \le \theta \le \theta_2(T) \right) = P_\theta\left( c_1(\theta) \le T \le c_2(\theta) \right) \ge 1 - \alpha
$$

## 18.10 Example of Neyman's Method

We use the population of section 18.7, with $\theta = \mu$ and known $\sigma$, but now for a general level $1 - \alpha$.

**Step 1. Statistic.** We choose the sample mean $T = \bar{X}_n \sim N\left( \theta, \frac{\sigma^2}{n} \right)$, whose distribution depends on $\theta$.

**Step 2. Limits.** Let $z_q := \Phi^{-1}(1 - q)$, which is the value that $N(0, 1)$ exceeds with probability $q$. The quantiles of $T$ are

$$
c_1(\theta) = \theta - z_{\alpha_1} \frac{\sigma}{\sqrt{n}} \qquad \text{and} \qquad c_2(\theta) = \theta + z_{\alpha_2} \frac{\sigma}{\sqrt{n}}
$$

If $\theta$ grows, the distribution function of $T$ and its two limits move to the right. The figure shows this for $\alpha_1 = \alpha_2 = 0.025$ and $\frac{\sigma}{\sqrt{n}} = 0.2$.

![Distribution function of T for θ = 0 and θ = 0.25, cut by horizontal lines at 0.025 and 0.975 at the limits c1 and c2 of each curve, which are −0.39 and 0.39 for θ = 0 and −0.14 and 0.64 for θ = 0.25](Attachments/neyman-distribution-limits.svg)

**Step 3. Join the two conditions.** $T$ is continuous, so $P_\theta\left( c_1(\theta) \le T \le c_2(\theta) \right) = 1 - \alpha$.

**Steps 4 and 5. Inversion and interval.** The limits are strictly increasing. For the observed mean $\bar{x}_n$, we solve $c_2(\theta_1) = \bar{x}_n$ and $c_1(\theta_2) = \bar{x}_n$, which gives the confidence interval for $\theta$ with level $1 - \alpha$.

$$
[\theta_1(\bar{x}_n), \ \theta_2(\bar{x}_n)] = \left[ \bar{x}_n - z_{\alpha_2} \frac{\sigma}{\sqrt{n}}, \ \bar{x}_n + z_{\alpha_1} \frac{\sigma}{\sqrt{n}} \right]
$$

In the figure, with $\frac{\sigma}{\sqrt{n}} = 1$ and $\bar{x}_n = 0.5$, a vertical cut of the band gives the probable values of $T$ for one $\theta$. The horizontal cut at $t = \bar{x}_n$ gives the confidence interval.

![Increasing lines c1 and c2 as functions of θ, with the band between them. The horizontal line at the observed mean 0.5 cuts c2 at θ1 = −1.46 and c1 at θ2 = 2.46, and the segment between them is the confidence interval](Attachments/neyman-inversion.svg)

For $\alpha_1 = \alpha_2 = 0.025$, $z_{0.025} \approx 1.96$ and we get the same interval as in section 18.7.

## 18.11 Confidence Intervals for Normal Populations

We have a simple random sample $(X_1, X_2, \dots, X_n)$ from a population $N(\mu, \sigma^2)$. For each parameter we use the **pivotal quantity method** (see section 18.6). We put the pivotal quantity between two quantiles that leave $\frac{\alpha}{2}$ at each end, and we solve for the parameter. The distributions come from [16 Sampling Distributions of the Mean and Variance](16-mean-and-variance-sample-distributions.md).

**Definition (notation of the quantiles).** The values that $N(0, 1)$, $t_k$ and $\chi_k^2$ **exceed with probability $\alpha$** are

$$
z_\alpha := \Phi^{-1}(1 - \alpha) \qquad t_{k; \alpha} := F_{t_k}^{-1}(1 - \alpha) \qquad \chi_{k; \alpha}^2 := F_{\chi_k^2}^{-1}(1 - \alpha)
$$

Here $\Phi$, $F_{t_k}$ and $F_{\chi_k^2}$ are the distribution functions, and $k$ is the number of degrees of freedom.

## 18.12 Interval for the Mean with Unknown Variance

We replace the unknown $\sigma$ with the sample quasi-standard deviation $S$. By Student's theorem, the pivotal quantity is

$$
\frac{\bar{X}_n - \mu}{S / \sqrt{n}} \sim t_{n-1}
$$

This distribution is symmetric about $0$, so the critical constants are $\pm t_{n-1; \alpha/2}$. We solve for $\mu$ as in section 18.7, and the confidence interval with level $1 - \alpha$ is

$$
\left[ \bar{x}_n - t_{n-1; \alpha/2} \frac{s}{\sqrt{n}}, \ \bar{x}_n + t_{n-1; \alpha/2} \frac{s}{\sqrt{n}} \right]
$$

The constant is larger than with known $\sigma$, because $S$ adds uncertainty. At level $0.95$ with $n = 10$, it is $2.26$ and not $1.96$. For large $n$ the two are almost equal.

## 18.13 Interval for the Variance

**Known mean.** The pivotal quantity is a sum of $n$ squares of independent $N(0, 1)$ variables.

$$
\sum_{i=1}^{n} \frac{(X_i - \mu)^2}{\sigma^2} \sim \chi_n^2
$$

The chi-square distribution is not symmetric, so the two critical constants are different quantiles.

$$
P_\sigma\left( \chi_{n; 1 - \alpha/2}^2 \le \sum_{i=1}^{n} \frac{(X_i - \mu)^2}{\sigma^2} \le \chi_{n; \alpha/2}^2 \right) = 1 - \alpha
$$

Because $\sigma^2$ is in the denominator, the **larger** quantile gives the **lower** limit. The confidence interval for $\sigma^2$ with level $1 - \alpha$ is

$$
\left[ \frac{1}{\chi_{n; \alpha/2}^2} \sum_{i=1}^{n} (x_i - \mu)^2, \ \frac{1}{\chi_{n; 1 - \alpha/2}^2} \sum_{i=1}^{n} (x_i - \mu)^2 \right]
$$

**Unknown mean.** This is the usual case. We replace $\mu$ with $\bar{X}_n$ and lose one degree of freedom, by Fisher's theorem.

$$
\sum_{i=1}^{n} \frac{(X_i - \bar{X}_n)^2}{\sigma^2} = \frac{(n-1) S^2}{\sigma^2} \sim \chi_{n-1}^2
$$

In the same way, the confidence interval for $\sigma^2$ with level $1 - \alpha$ is

$$
\left[ \frac{(n-1) s^2}{\chi_{n-1; \alpha/2}^2}, \ \frac{(n-1) s^2}{\chi_{n-1; 1 - \alpha/2}^2} \right]
$$

In the two cases, the square roots of the limits give an interval for $\sigma$ with the same level.

## 18.14 Confidence Region for the Mean and the Variance

To estimate $\mu$ and $\sigma^2$ **at the same time**, we need a confidence region (see section 18.4). It is the set of the points $(\mu, \sigma^2)$ that satisfy two conditions for the observed sample.

$$
-z_{\alpha/2} \le \frac{\bar{x}_n - \mu}{\sigma / \sqrt{n}} \le z_{\alpha/2} \qquad \text{and} \qquad \chi_{n-1; 1 - \beta/2}^2 \le \frac{(n-1) s^2}{\sigma^2} \le \chi_{n-1; \beta/2}^2
$$

Before the data, the first condition is true with probability $1 - \alpha$ and the second one with probability $1 - \beta$. Their pivotal quantities are independent by Fisher's theorem, so the level of the region is $(1 - \alpha)(1 - \beta)$.

**Shape.** We solve the two conditions for $\sigma^2$.

$$
\sigma^2 \ge \frac{n (\bar{x}_n - \mu)^2}{z_{\alpha/2}^2} \qquad \text{and} \qquad \frac{(n-1) s^2}{\chi_{n-1; \beta/2}^2} \le \sigma^2 \le \frac{(n-1) s^2}{\chi_{n-1; 1 - \beta/2}^2}
$$

The region is the part of a horizontal band that is inside a parabola with its vertex at $\mu = \bar{x}_n$. It is wider for a larger $\sigma^2$, because $\bar{X}_n$ is then a less precise estimator of $\mu$.

The figure shows the region for $n = 10$, $\bar{x}_n = 0$, $s = 1.5$ and $\alpha = \beta = 0.05$. The level is $0.95^2 = 0.9025$, not $0.95$.

![Confidence region in the plane of μ and σ², inside a parabola with its vertex at μ = 0 and between the horizontal lines σ² = 1.06 and σ² = 7.50, with the point of the sample mean and the sample quasi-variance inside it](Attachments/confidence-region-mean-variance.svg)

## 18.15 Confidence Intervals for Large Samples

The exact distribution of a statistic is often difficult to find, but we can know its **asymptotic distribution**, which is the limit distribution when $n \to \infty$. Frequently we have a sequence of statistics $T_n$ such that

$$
\frac{T_n - \theta}{\sigma_n(\theta)} \xrightarrow{d} N(0, 1)
$$

where $\theta$ is the parameter of interest and $\sigma_n(\theta)$ depends on $n$ and on $\theta$. The method uses this **convergence in distribution** to the standard normal (see [12 Law of Large Numbers](12-law-of-large-numbers.md)). For a sufficiently large $n$,

$$
P_\theta\left( -z_{\alpha/2} \le \frac{T_n - \theta}{\sigma_n(\theta)} \le z_{\alpha/2} \right) \approx 1 - \alpha
$$

We solve for $\theta$ in the inequalities and get an **approximate confidence interval** with level $1 - \alpha$. The quotient is an approximate pivotal quantity, because only its limit distribution does not depend on $\theta$.
