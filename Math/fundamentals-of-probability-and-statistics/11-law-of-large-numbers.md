# 11 Law of Large Numbers

The **Law of Large Numbers (LLN)** states that the average of a large number of independent, identical random trials approaches the expected value of the distribution as the sample size $n$ grows (see [9 Expected Value](09-expected-value.md)).

Let $X_1, X_2, \dots$ be independent and identically distributed (i.i.d.) random variables on $(\Omega, \Sigma, P)$, each a measurable map $X_i : \Omega \to \mathbb{R}$ (see [7 Random Variables](07-random-variables.md)). Because they are identically distributed, they all share the same finite expected value $\mu = E[X_i]$. The **sample mean** is the map $\bar{X}_n : \Omega \to \mathbb{R}$ given by

$$
\bar{X}_n(\omega) = \frac{1}{n} \sum_{i=1}^{n} X_i(\omega)
$$

Because a finite linear combination of random variables is measurable, $\bar{X}_n$ is itself a random variable, whereas $\mu$ is a fixed number. In short notation, we write $\bar{X}_n = \frac{1}{n} \sum_{i=1}^{n} X_i$.

The Law of Large Numbers says that

$$
\frac{X_1 + X_2 + \cdots + X_n}{n} \xrightarrow{n \to \infty} \mu
$$

We want to know whether this sequence of random variables converges to a constant, what that constant is when it does, and what it means for a sequence of random variables to converge, that is, in which sense the convergence holds. The law has two main forms, the **Weak Law of Large Numbers (WLLN)** and the **Strong Law of Large Numbers (SLLN)**, which differ in the type of convergence represented by the arrow.

## 11.1 Chebyshev's Inequality

To study how tightly a random variable concentrates around its mean, we need an upper bound on the probability of large deviations that works without knowing the exact shape of the distribution. **Chebyshev's inequality** provides this bound in a general form using a non-negative function $\varphi$, and yields the classical variance bound as a special case (see [10 Variance, Skewness and Kurtosis](10-variance-skewness-and-kurtosis.md)).

**Theorem (generalized Chebyshev's inequality).** Let $X$ be a random variable, and let $\varphi : \mathbb{R} \to [0, \infty)$ be an even ($\varphi(x) = \varphi(-x)$ for all $x \in \mathbb{R}$), measurable function that is non-decreasing on $[0, \infty)$. For every $t > 0$ with $\varphi(t) > 0$,

$$
P(|X| \ge t) \le \frac{E[\varphi(X)]}{\varphi(t)}
$$

**Proof.** Because $\varphi$ is even and non-decreasing on $[0, \infty)$, every outcome in the event $\lbrace |X| \ge t \rbrace$ satisfies $\varphi(X) = \varphi(|X|) \ge \varphi(t)$. Because $\varphi \ge 0$ everywhere, restricting the integral over $\Omega$ to $\lbrace |X| \ge t \rbrace$ can only decrease its value, and pulling the constant $\varphi(t)$ out of the integral gives

$$
E[\varphi(X)] = \int_{\Omega} \varphi(X) dP \ge \int_{\lbrace |X| \ge t \rbrace} \varphi(X) dP \ge \int_{\lbrace |X| \ge t \rbrace} \varphi(t) dP = \varphi(t) P(|X| \ge t)
$$

Dividing both sides by $\varphi(t) > 0$ gives $P(|X| \ge t) \le \frac{E[\varphi(X)]}{\varphi(t)}$. $\blacksquare$

Two standard inequalities follow immediately from this result.

- **Markov's inequality.** Taking $\varphi(x) = |x|$ gives $P(|X| \ge t) \le \frac{E[|X|]}{t}$ for every $t > 0$.
- **Classical Chebyshev's inequality.** Applying the theorem to the centered variable $X - \mu$ with $\varphi(x) = x^2$ and $t = \varepsilon > 0$ gives, for any random variable $X$ with finite expected value $\mu = E[X]$ and finite variance $\sigma^2 = V[X] = E[(X - \mu)^2]$,

$$
P(|X - \mu| \ge \varepsilon) \le \frac{V[X]}{\varepsilon^2} = \frac{\sigma^2}{\varepsilon^2}
$$

Equivalently, taking the complement gives

$$
P(|X - \mu| < \varepsilon) \ge 1 - \frac{\sigma^2}{\varepsilon^2}
$$

Setting $\varepsilon = k\sigma$ with $k > 0$ and $\sigma > 0$ writes the classical bound in units of standard deviations,

$$
P(|X - \mu| \ge k\sigma) \le \frac{1}{k^2}
$$

For any distribution with finite variance, at most $\frac{1}{4}$ ($25\%$) of the probability lies at least $2$ standard deviations from the mean, and at most $\frac{1}{9}$ (about $11.1\%$) lies at least $3$ standard deviations from the mean.

> [!NOTE]
> **Key idea**
>
> Chebyshev's inequality gives an **upper bound** on the probability that $X$ moves away from its mean $\mu$ by an amount $\varepsilon$. If the **variance is small**, it is unlikely that $X$ deviates from its mean $\mu$ by more than $\varepsilon$.

## 11.2 Convergence in Probability

**Definition (convergence in probability).** Let $X_1, X_2, \dots$ be a sequence of random variables and $X$ be a random variable on the same probability space $(\Omega, \Sigma, P)$. We say that $X_n$ **converges in probability** to $X$, and write $X_n \xrightarrow{p} X$ as $n \to \infty$, if for every $\varepsilon > 0$,

$$
\lim_{n \to \infty} P(|X_n - X| \ge \varepsilon) = 0
$$

Equivalently, $\lim_{n \to \infty} P(|X_n - X| < \varepsilon) = 1$ for every $\varepsilon > 0$.

For each fixed $\varepsilon > 0$, the quantity $P(|X_n - X| \ge \varepsilon)$ is an ordinary real number in $[0, 1]$, so the limit as $n \to \infty$ is a standard limit of a sequence of real numbers (see [2 Sequences of Sets](02-sequences-of-sets.md)).

Convergence in probability does not require that $X_n(\omega)$ converge to $X(\omega)$ for every individual outcome $\omega \in \Omega$. Instead, it means that as $n$ grows, the probability of observing a gap of at least $\varepsilon$ between $X_n$ and $X$ becomes arbitrarily small, no matter how tight the tolerance $\varepsilon$ is.

When the limit is a constant $\mu$ (viewed as the constant random variable $X(\omega) = \mu$), the definition becomes $\lim_{n \to \infty} P(|X_n - \mu| \ge \varepsilon) = 0$.

> [!NOTE]
> **Key idea**
>
> The probability (or measure) of the event $\lbrace |X_n - X| \ge \varepsilon \rbrace$, with $\varepsilon > 0$ fixed, **tends to zero** as $n \to \infty$.

## 11.3 Weak Law of Large Numbers (WLLN)

**Theorem (Weak Law of Large Numbers).** Let $X_1, X_2, \dots$ be i.i.d. random variables with finite expected value $\mu = E[X_i]$ and finite variance $\sigma^2 = V[X_i]$. Then the sample mean $\bar{X}_n$ converges in probability to $\mu$,

$$
\bar{X}_n \xrightarrow{p} \mu \qquad \text{that is,} \qquad \lim_{n \to \infty} P(|\bar{X}_n - \mu| \ge \varepsilon) = 0 \quad \text{for every } \varepsilon > 0
$$

For large $n$, positive and negative deviations offset each other and $\bar{X}_n$ **concentrates around $\mu$**. The theorem does not guarantee that $\bar{X}_n = \mu$ for any finite $n$, only that the probability of straying by at least $\varepsilon$ shrinks to $0$.

**Proof.** By linearity of expectation and the properties of variance for independent variables (see [9 Expected Value](09-expected-value.md) and [10 Variance, Skewness and Kurtosis](10-variance-skewness-and-kurtosis.md)),

$$
E[\bar{X}_n] = \frac{1}{n} \sum_{i=1}^{n} E[X_i] = \mu \qquad V[\bar{X}_n] = \frac{1}{n^2} \sum_{i=1}^{n} V[X_i] = \frac{\sigma^2}{n}
$$

Applying Chebyshev's inequality to $\bar{X}_n$ gives, for every $\varepsilon > 0$,

$$
0 \le P(|\bar{X}_n - \mu| \ge \varepsilon) \le \frac{V[\bar{X}_n]}{\varepsilon^2} = \frac{\sigma^2}{n \varepsilon^2} \xrightarrow{n \to \infty} 0
$$

Hence $\lim_{n \to \infty} P(|\bar{X}_n - \mu| \ge \varepsilon) = 0$, or equivalently $\lim_{n \to \infty} P(|\bar{X}_n - \mu| < \varepsilon) = 1$, so $\bar{X}_n \xrightarrow{p} \mu$. $\blacksquare$

### Intuition with a Fair Coin

Toss a fair coin $n$ times with $X_i = 1$ for heads and $X_i = 0$ for tails, so $\mu = 0.5$ and $\sigma = 0.5$. The sample mean $\bar{X}_n$ is the observed proportion of heads, with standard deviation $\sigma[\bar{X}_n] = \frac{0.5}{\sqrt{n}}$.

For a tolerance of $\varepsilon = 0.05$, the table below gives the probability that the proportion of heads lands outside $(0.45, 0.55)$.

| Number of tosses ($n$) | Heads outside $(0.45, 0.55)$ | $\sigma[\bar{X}_n]$ | $P(\|\bar{X}_n - 0.5\| \ge 0.05)$ |
| --- | --- | --- | --- |
| $50$ | $\le 22$ or $\ge 28$ | $0.071$ | $48.0\%$ |
| $100$ | $\le 45$ or $\ge 55$ | $0.050$ | $36.8\%$ |
| $1000$ | $\le 450$ or $\ge 550$ | $0.016$ | $0.17\%$ |

With $50$ tosses, missing the band happens almost half the time. With $100$ tosses it drops to about a third, and with $1000$ tosses it happens less than $1$ in $500$ runs. This happens not because the coin remembers past streaks, but because random fluctuations in the head count grow like $\sqrt{n}$ while the denominator grows like $n$, diluting them as $n$ increases.

## 11.4 Almost Sure Convergence

**Definition (almost sure convergence).** Let $X_1, X_2, \dots$ be a sequence of random variables and $X$ be a random variable on the same probability space $(\Omega, \Sigma, P)$. We say that $X_n$ **converges almost surely** to $X$, and write $X_n \xrightarrow{\text{a.s.}} X$ as $n \to \infty$, if

$$
P\left(\left\lbrace \omega \in \Omega : \lim_{n \to \infty} X_n(\omega) = X(\omega) \right\rbrace\right) = 1
$$

Equivalently, the set of outcomes $\omega \in \Omega$ for which $X_n(\omega)$ fails to converge to $X(\omega)$ has **probability zero**,

$$
P\left(\left\lbrace \omega \in \Omega : \lim_{n \to \infty} X_n(\omega) \neq X(\omega) \right\rbrace\right) = 0
$$

Notice the difference with convergence in probability. In convergence in probability, the limit sits outside the probability, measuring how likely a large error is at each individual $n$. In almost sure convergence, the limit sits inside the probability, requiring ordinary pointwise convergence of the real sequence $X_n(\omega)$ to $X(\omega)$ for almost every realization $\omega$ (excluding at most a null set, such as getting heads on every single toss forever).

Almost sure convergence is strictly stronger than convergence in probability, because $X_n \xrightarrow{\text{a.s.}} X$ always implies $X_n \xrightarrow{p} X$, whereas the converse does not hold in general.

## 11.5 Kolmogorov's Theorem

**Definition (integrability).** A random variable $X$ is **integrable** if $E[|X|] < \infty$ (see [9 Expected Value](09-expected-value.md)).

**Theorem (Kolmogorov).** Let $\lbrace X_n \rbrace_{n=1}^{\infty}$ be i.i.d. random variables and define the partial sum $S_n = X_1 + \dots + X_n$, so that $\frac{S_n}{n} = \bar{X}_n$. Then there exists $\mu \in \mathbb{R}$ such that

$$
\frac{S_n}{n} \xrightarrow{\text{a.s.}} \mu \qquad \text{if and only if} \qquad X_n \text{ is integrable}
$$

and, in that case, $E[X_n] = \mu$.

Unlike the Chebyshev proof of the WLLN, Kolmogorov's theorem does not require a finite variance $\sigma^2$. Integrability ($E[|X_n|] < \infty$) is both sufficient and necessary for $\frac{S_n}{n}$ to converge almost surely to a finite constant. Because almost sure convergence implies convergence in probability, it also gives the WLLN under integrability alone.

## 11.6 Strong Law of Large Numbers (SLLN)

Kolmogorov's theorem gives the **Strong Law of Large Numbers (SLLN)**. It states that for **almost every trajectory $\omega \in \Omega$**, the sample mean converges to the expected value $\mu$,

$$
\lim_{n \to \infty} \frac{X_1(\omega) + X_2(\omega) + \dots + X_n(\omega)}{n} = \mu
$$

Here a **trajectory** is one complete realization of the sequence of trials, such as one infinite sequence of coin tosses. This provides the mathematical justification for the intuitive idea that the average of many independent observations approaches the expected value.

> [!NOTE]
> **Difference between WLLN and SLLN**
>
> - **WLLN.** For large $n$, the **probability** that the sample mean is far from $\mu$ is small.
> - **SLLN.** With probability $1$, the sample mean will **eventually** stabilize around $\mu$ and stay close to it forever.


