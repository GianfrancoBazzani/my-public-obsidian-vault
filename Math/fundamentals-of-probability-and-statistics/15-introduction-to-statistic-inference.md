# 15 Introduction to Statistical Inference

Probability theory goes from a known distribution to the probability of each event. **Statistical inference** goes the opposite way, from observed data to the unknown distribution that produced them. It works because the average of a growing sample approaches the expected value (see [12 Law of Large Numbers](12-law-of-large-numbers.md)), with approximately normal fluctuations around it (see [13 Central Limit Theorem](13-central-limit-theorem.md)).

## 15.1 The Problem of Statistics

The goal is to **estimate the theoretical distribution $F$ of a random variable $X$ from a sample**.

**Example (weight).** Let $X$ be the weight of an individual in a population. What is the probability that it falls in an arbitrary interval $(a, b]$? It is enough to know, for every $x > 0$, the probability that the weight of a random individual is at most $x$. This is the distribution function $F$, which gives the probability of any interval by subtraction (see [6 Distribution Functions](06-distribution-functions.md)).

$$
F(x) := P(X \le x) \qquad \Rightarrow \qquad P(a < X \le b) = F(b) - F(a)
$$

We cannot weigh the whole population, so $F$ is unknown. We weigh only a part of it, the **sample**, and estimate $F$ from those data.

$$
\text{Sample of } X \xrightarrow{\text{Statistical inference}} F
$$

The sample must be **representative**, so it must reflect the composition of the population. A sample of only athletes would give a wrong $F$.

## 15.2 The Family of Candidate Distributions

In principle, $X$ can have infinitely many theoretical distributions. Before looking at the sample, we decide which ones to consider.

**Definition (family of candidates).** The family $\mathcal{F}$ is the set of theoretical distributions that could be the true distribution of the population.

It reflects our **prior knowledge** of the phenomenon. The more we know, the smaller it is, and the sample guides the choice inside it.

- **Very broad knowledge.** $\mathcal{F} = \lbrace F_1, F_2 \rbrace$, a choice between two distributions.
- **Partial knowledge.** We know the form of $F$ but not its **parameters**. If weight is approximately normal, then $\mathcal{F} = \lbrace N(\mu, \sigma^2) : \mu \in \mathbb{R}, \sigma > 0 \rbrace$, and we only estimate $\mu$ and $\sigma^2$. This particular case of inference is called **parameter estimation**.
- **Total ignorance.** $\mathcal{F}$ is the set of all one-dimensional distributions.

## 15.3 Parameter Space

**Definition (parameter space).** The **parameter space** $\Theta \subseteq \mathbb{R}^k$ is the set of all possible values of the parameter $\theta$, which has one or more dimensions.

Each $\theta$ identifies one candidate distribution $F_\theta$, so estimating $F$ reduces to estimating the $k$ numbers in $\theta$.

$$
\mathcal{F} = \lbrace F_\theta \mid \theta \in \Theta \subseteq \mathbb{R}^k \rbrace
$$

**Example (normal).** $\theta = (\mu, \sigma^2)$, so $k = 2$. The variance must be positive, so $\Theta = \mathbb{R} \times (0, \infty)$.

## 15.4 Random Sample

**Definition (random sample).** A **random sample** of size $n$ consists of $n$ random variables $X_1, X_2, \dots, X_n$ with common distribution $F_\theta$. A **realization** of it is a vector $(x_1, x_2, \dots, x_n)$ of $n$ real numbers.

**Example (weight).** Before we weigh $n$ individuals, $X_1, X_2, \dots, X_n$ are their potential weights, each with distribution $F$. After we weigh them, $(x_1, x_2, \dots, x_n)$ are their observed weights.

Technically, $X_i$ is a function on the sample space $\Omega$, and $x_i$ is its value at the outcome $\omega \in \Omega$ that the experiment fixes (see [7 Random Variables](07-random-variables.md)).

$$
X_i : \Omega \to \mathbb{R}_{>0} \qquad \text{while} \qquad x_i = X_i(\omega)
$$

> [!NOTE]
> **Key idea**
>
> Uppercase $X_i$ is random and lowercase $x_i$ is a number. The data are one realization of the random sample.

## 15.5 Distribution of the Sample

**Definition (distribution of the sample).** The **distribution of the sample** is the joint distribution of $X_1, X_2, \dots, X_n$ (see [8 Multivariable Distributions](08-multivariable-distributions.md)).

In general, it depends on the procedure that selects the sample. It is not the **sampling distribution**, which in English usually means the distribution of a quantity calculated from the sample, such as its mean (see section 15.8).

## 15.6 Simple Random Sample

**Definition (simple random sample).** A **simple random sample** is a random sample whose variables $X_1, X_2, \dots, X_n$ are independent and identically distributed (i.i.d.).

Independence turns the joint distribution into the product of the marginals, and all the marginals are the same $F_\theta \in \mathcal{F}$. Thus $\theta$ is the only unknown in the distribution of the sample.

$$
F_{X_1, X_2, \dots, X_n}(x_1, x_2, \dots, x_n) = \prod_{i=1}^{n} F_{X_i}(x_i) = \prod_{i=1}^{n} F_\theta(x_i)
$$

**Not every random sample is simple.** If we sample a discrete variable **without replacement**, the first draw changes what is left for the second one, so the variables are not independent.

$$
P(X_2 = x_2 \mid X_1 = x_1) \ne P(X_2 = x_2)
$$

**Example (balls).** We draw two balls without replacement from an urn with balls $1$, $2$ and $3$. Then $P(X_2 = 1) = \frac{1}{3}$, but $P(X_2 = 1 \mid X_1 = 1) = 0$, because ball $1$ cannot appear again. The two variables have the same distribution, but they are not independent.

For simplicity, from here on we use only simple random samples.

> [!WARNING]
> **Two meanings of simple random sample**
>
> In survey sampling, it usually means a sample **without** replacement where every group of $n$ individuals is equally likely. Here it always means i.i.d. variables.

## 15.7 Statistics

To study the population, we summarize the sample with functions of $X_1, X_2, \dots, X_n$, which are called **statistics**.

**Definition (statistic).** Let the **sample space** $\mathcal{X} \subseteq \mathbb{R}^n$ be the set of all possible samples of size $n$. A **statistic** is any function

$$
T : \mathcal{X} \to \mathbb{R}^k
$$

such that $T(X_1, X_2, \dots, X_n)$ is a random vector. Technically, $T$ is a **measurable** function, with the respective $\sigma$-algebras of $\mathcal{X}$ and $\mathbb{R}^k$ (see [7 Random Variables](07-random-variables.md)).

**Example (sample mean).** One of the most important statistics, with $k = 1$, is

$$
\bar{X}_n = T(X_1, X_2, \dots, X_n) := \frac{1}{n} \sum_{i=1}^{n} X_i
$$

- **$\mathcal{X}$ is not $\Omega$.** An element of $\mathcal{X}$ is a vector of data $(x_1, x_2, \dots, x_n)$, and an element of $\Omega$ is an outcome $\omega$.
- **$k$ is the number of values that $T$ returns**, not the number of parameters in $\theta$. It is often $1$, but the pair of the minimum and the maximum has $k = 2$.
- **$T$ cannot contain the unknown $\theta$**, because we calculate it from the data alone. If $\mu$ is unknown, $\bar{X}_n - \mu$ is not a statistic.

## 15.8 Sampling Distribution of the Sample Mean

A statistic is random before we observe the data, so it has its own distribution, the **sampling distribution**.

**Mean and variance.** For a simple random sample with mean $\mu$ and variance $\sigma^2$ (see the proof in [12 Law of Large Numbers](12-law-of-large-numbers.md)),

$$
E[\bar{X}_n] = \mu \qquad \text{and} \qquad V[\bar{X}_n] = \frac{\sigma^2}{n} \to 0 \quad \text{as } n \to \infty
$$

The standard deviation is $\frac{\sigma}{\sqrt{n}}$, so to divide it by $2$ we need a sample $4$ times larger.

**Normal case.** If the $X_i$ are also **normal**, then for every $n$

$$
\bar{X}_n \sim N\left(\mu, \frac{\sigma^2}{n}\right)
$$

because the sum of independent normal variables is normal, also after we divide it by $n$. For other data with finite variance, this is only an approximation for large $n$ (see [13 Central Limit Theorem](13-central-limit-theorem.md)).

> [!WARNING]
> **The sample mean is not the population mean**
>
> $\bar{X}_n$ is a statistic, so it is a **random variable** that changes from sample to sample. $\mu$ is a **fixed number**, usually unknown. $\bar{X}_n$ is an **estimation** of $\mu$ that becomes more precise as $n$ grows, but the two concepts are not the same.

## 15.9 Sample Moments

**Sample moments** are statistics that describe different features of the sample, such as its center and its spread.

**Definition (sample moments).** The **sample moment of order $k$ about the origin** and the **sample moment of order $k$ about the sample mean** are

$$
\hat{\mu}_k^0(X_1, X_2, \dots, X_n) := \frac{1}{n} \sum_{i=1}^{n} X_i^k \qquad \text{and} \qquad \hat{\mu}_k(X_1, X_2, \dots, X_n) := \frac{1}{n} \sum_{i=1}^{n} (X_i - \bar{X}_n)^k
$$

The hat means "calculated from the sample". Each sample moment estimates a population moment (see [9 Expected Value](09-expected-value.md)), with the sample average in place of the expected value and $\bar{X}_n$ in place of $\mu$.

| Moment of order $k$ | Population (fixed number) | Sample (statistic) |
|---|---|---|
| About the origin | $\alpha_k = E[X^k]$ | $\hat{\mu}_k^0$ |
| About the mean | $\mu_k = E[(X - \mu)^k]$ | $\hat{\mu}_k$ |

## 15.10 Statistics from Sample Moments

One moment of any order is a statistic with one value, and the first $K$ moments together are a statistic with $K$ values.

$$
T = \hat{\mu}_k^0 \in \mathbb{R} \qquad \text{or} \qquad T = (\hat{\mu}_1^0, \hat{\mu}_2^0, \dots, \hat{\mu}_K^0) \in \mathbb{R}^K
$$

The two most important moments are the **sample mean**, which measures the central tendency, and the **sample variance**, which measures the dispersion.

$$
\bar{X}_n = \hat{\mu}_1^0 \qquad \text{and} \qquad \hat{\mu}_2 = \frac{1}{n} \sum_{i=1}^{n} (X_i - \bar{X}_n)^2
$$

**Definition (sample quasi-variance).** For $n \ge 2$,

$$
S^2 = \frac{1}{n-1} \sum_{i=1}^{n} (X_i - \bar{X}_n)^2 = \frac{n}{n-1} \hat{\mu}_2
$$

The factor $\frac{n}{n-1}$ is a correction, because $\hat{\mu}_2$ is, on average, smaller than $\sigma^2$. The mean $\bar{X}_n$ comes from the same data, so the sum of squared deviations from it is never larger than the sum from $\mu$.

**Example (three weights).** For $60$, $70$ and $80$ kg, $\bar{X}_n = 70$ kg and the deviations are $-10$, $0$ and $10$. Their average is $\hat{\mu}_1 = 0$, as in every sample. Then $\hat{\mu}_2 = \frac{200}{3} \approx 66.7$ kg² and $S^2 = \frac{200}{2} = 100$ kg². For $n = 1000$, the factor is only $1.001$.

> [!WARNING]
> **The name "sample variance"**
>
> Many books in English use it for $S^2$, not for $\hat{\mu}_2$. Always check if the formula divides by $n$ or by $n - 1$.

## 15.11 Empirical Distribution

The moments summarize the sample in a few numbers. The empirical distribution uses the whole sample to estimate $F$ itself.

**Definition (empirical distribution function).** For a sample $x_1, x_2, \dots, x_n$ and each $x \in \mathbb{R}$, the **empirical distribution function** is the proportion of observations less than or equal to $x$.

$$
F_n^\ast(x) = \frac{\text{number of observations } x_i \le x}{n} = \frac{1}{n} \sum_{i=1}^{n} \mathbf{1}_{(-\infty, x]}(x_i)
$$

The **indicator function** $\mathbf{1}_{(-\infty, x]}(x_i)$ is $1$ if $x_i \le x$ and $0$ if not, so the sum counts the observations up to $x$.

$F_n^\ast$ is a **step function** that increases by $\frac{1}{n}$ at each observation. If a value appears $m$ times, the step is $\frac{m}{n}$.

**Example (five weights).** For $72$, $58$, $81$, $64$ and $67$ kg, each step is $\frac{1}{5} = 0.2$. At $x = 70$, $F_5^\ast(70) = \frac{3}{5} = 0.6$, because three of the five weights are at most $70$ kg.

![Empirical distribution function of five weights, a step function that increases by 0.2 at 58, 64, 67, 72 and 81 kg, from 0 to 1](Attachments/empirical-distribution.svg)

> [!NOTE]
> **Key idea**
>
> $F(x)$ is the probability of a value of at most $x$ in the population, and $F_n^\ast(x)$ is the proportion of such values in the sample. For each $x$, this proportion is an average, so it approaches $F(x)$ as $n$ grows (see [12 Law of Large Numbers](12-law-of-large-numbers.md)).

## 15.12 Glivenko-Cantelli Theorem

The law of large numbers gives $F_n^\ast(x) \to F(x)$ separately for each $x$. The Glivenko-Cantelli theorem is stronger, because $F_n^\ast$ **converges uniformly** to $F$, which means that the whole function approaches $F$ at all $x$ at the same time.

The distance between the two functions is the largest vertical gap between their graphs, which is the **supremum norm**.

$$
\lVert F_n^\ast - F \rVert_{L^\infty} := \sup_{x \in \mathbb{R}} |F_n^\ast(x) - F(x)|
$$

**Theorem (Glivenko-Cantelli).** Let $X_1, X_2, \dots$ be a sequence of independent random variables with common distribution $F$, and let $F_n^\ast$ be the empirical distribution function of the simple random sample $(X_1, X_2, \dots, X_n)$. Then

$$
\lim_{n \to \infty} \lVert F_n^\ast - F \rVert_{L^\infty} = 0 \qquad \text{almost surely}
$$

Here $F_n^\ast$ depends on the random variables $X_i$, so the gap is also random and has a value for each outcome $\omega$. **Almost surely** means that the gap goes to $0$ with probability $1$ (see [12 Law of Large Numbers](12-law-of-large-numbers.md)).

$$
P\left( \left\lbrace \omega : \lim_{n \to \infty} \lVert F_n^\ast - F \rVert_{L^\infty}(\omega) = 0 \right\rbrace \right) = 1
$$

**Geometric interpretation.** Take the five weights of the previous section, and suppose that the theoretical distribution is $N(70, 8^2)$. The largest gap is at $x = 67$, where

$$
\lVert F_5^\ast - F \rVert_{L^\infty} = |F_5^\ast(67) - F(67)| \approx |0.6 - 0.354| \approx 0.25
$$

![Empirical distribution function of five weights, in steps, and the curve of the theoretical distribution, with the largest vertical gap of approximately 0.25 at 67 kg](Attachments/glivenko-cantelli.svg)

As $n$ grows, the steps become smaller and more numerous, and the largest gap goes to $0$.

> [!NOTE]
> **Key idea**
>
> For large samples, the empirical distribution is a reliable approximation of the unknown theoretical distribution $F$, with no assumption about its shape. This is why it is possible to learn a distribution from data.
