# 12 Law of Large Numbers

The **Law of Large Numbers (LLN)** states that the average of a large number of independent, identical random trials approaches the expected value of the distribution as the sample size $n$ grows (see [9 Expected Value](09-expected-value.md)).

Let $X_1, X_2, \dots$ be independent and identically distributed (i.i.d.) random variables on $(\Omega, \Sigma, P)$, each a measurable map $X_i : \Omega \to \mathbb{R}$ (see [7 Random Variables](07-random-variables.md)). Because they are identically distributed, they all share the same finite expected value $\mu = E[X_i]$. The **sample mean** is the map $\bar{X}_n : \Omega \to \mathbb{R}$ given by

$$
\bar{X}_n(\omega) = \frac{1}{n} \sum_{i=1}^{n} X_i(\omega)
$$

Because a finite linear combination of random variables is measurable, $\bar X_n$ is itself a random variable, whereas $\mu$ is a fixed number. In short notation, we write $\bar X_n = \frac{1}{n} \sum_{i=1}^{n} X_i$.

The Law of Large Numbers says that

$$
\frac{X_1 + X_2 + \cdots + X_n}{n} \xrightarrow{n \to \infty} \mu
$$

We want to know whether this sequence of random variables converges to a constant, what that constant is when it does, and what it means for a sequence of random variables to converge, that is, in which sense the convergence holds. The law has two main forms, the **Weak Law of Large Numbers (WLLN)** and the **Strong Law of Large Numbers (SLLN)**, which differ in the type of convergence represented by the arrow.

## 12.1 Chebyshev's Inequality

To study how tightly a random variable concentrates around its mean, we need an upper bound on the probability of large deviations that works without knowing the exact shape of the distribution. **Chebyshev's inequality** provides this bound in a general form using a non-negative function $\varphi$, and yields the classical variance bound as a special case (see [10 Variance, Skewness and Kurtosis](10-variance-skewness-and-kurtosis.md)).

**Theorem (generalized Chebyshev's inequality).** Let $X$ be a random variable, and let $\varphi : \mathbb{R} \to [0, \infty)$ be an even ($\varphi(x) = \varphi(-x)$ for all $x \in \mathbb{R}$), measurable function that is non-decreasing on $[0, \infty)$. For every $t \gt 0$ with $\varphi(t) \gt 0$,

$$
P(|X| \ge t) \le \frac{E[\varphi(X)]}{\varphi(t)}
$$

**Proof.** Because $\varphi$ is even and non-decreasing on $[0, \infty)$, every outcome in the event $\lbrace |X| \ge t \rbrace$ satisfies $\varphi(X) = \varphi(|X|) \ge \varphi(t)$. Because $\varphi \ge 0$ everywhere, restricting the integral over $\Omega$ to $\lbrace |X| \ge t \rbrace$ can only decrease its value, and pulling the constant $\varphi(t)$ out of the integral gives

$$
E[\varphi(X)] = \int_{\Omega} \varphi(X) dP \ge \int_{\lbrace |X| \ge t \rbrace} \varphi(X) dP \ge \int_{\lbrace |X| \ge t \rbrace} \varphi(t) dP = \varphi(t) P(|X| \ge t)
$$

Dividing both sides by $\varphi(t) \gt 0$ gives $P(|X| \ge t) \le \frac{E[\varphi(X)]}{\varphi(t)}$. $\blacksquare$

Two standard inequalities follow immediately from this result.

- **Markov's inequality.** Taking $\varphi(x) = |x|$ gives $P(|X| \ge t) \le \frac{E[|X|]}{t}$ for every $t \gt 0$.
- **Classical Chebyshev's inequality.** Applying the theorem to the centered variable $X - \mu$ with $\varphi(x) = x^2$ and $t = \varepsilon \gt 0$ gives, for any random variable $X$ with finite expected value $\mu = E[X]$ and finite variance $\sigma^2 = V[X] = E[(X - \mu)^2]$,

$$
P(|X - \mu| \ge \varepsilon) \le \frac{V[X]}{\varepsilon^2} = \frac{\sigma^2}{\varepsilon^2}
$$

Equivalently, taking the complement gives

$$
P(|X - \mu| < \varepsilon) \ge 1 - \frac{\sigma^2}{\varepsilon^2}
$$

Setting $\varepsilon = k\sigma$ with $k \gt 0$ and $\sigma \gt 0$ writes the classical bound in units of standard deviations,

$$
P(|X - \mu| \ge k\sigma) \le \frac{1}{k^2}
$$

For any distribution with finite variance, at most $\frac{1}{4}$ ($25\%$) of the probability lies at least $2$ standard deviations from the mean, and at most $\frac{1}{9}$ (about $11.1\%$) lies at least $3$ standard deviations from the mean.

> [!NOTE]
> **Key idea**
>
> Chebyshev's inequality gives an **upper bound** on the probability that $X$ moves away from its mean $\mu$ by an amount $\varepsilon$. If the **variance is small**, it is unlikely that $X$ deviates from its mean $\mu$ by more than $\varepsilon$.

## 12.2 Convergence in Probability

**Definition (convergence in probability).** Let $X_1, X_2, \dots$ be a sequence of random variables and $X$ be a random variable on the same probability space $(\Omega, \Sigma, P)$. We say that $X_n$ **converges in probability** to $X$, and write $X_n \xrightarrow{p} X$ as $n \to \infty$, if for every $\varepsilon \gt 0$,

$$
\lim_{n \to \infty} P(|X_n - X| \ge \varepsilon) = 0
$$

Equivalently, $\lim_{n \to \infty} P(|X_n - X| \lt \varepsilon) = 1$ for every $\varepsilon \gt 0$.

For each fixed $\varepsilon \gt 0$, the quantity $P(|X_n - X| \ge \varepsilon)$ is an ordinary real number in $[0, 1]$, so the limit as $n \to \infty$ is a standard limit of a sequence of real numbers (see [2 Sequences of Sets](02-sequences-of-sets.md)).

Convergence in probability does not require that $X_n(\omega)$ converge to $X(\omega)$ for every individual outcome $\omega \in \Omega$. Instead, it means that as $n$ grows, the probability of observing a gap of at least $\varepsilon$ between $X_n$ and $X$ becomes arbitrarily small, no matter how tight the tolerance $\varepsilon$ is.

When the limit is a constant $\mu$ (viewed as the constant random variable $X(\omega) = \mu$), the definition becomes $\lim_{n \to \infty} P(|X_n - \mu| \ge \varepsilon) = 0$.

> [!NOTE]
> **Key idea**
>
> The probability (or measure) of the event $\lbrace |X_n - X| \ge \varepsilon \rbrace$, with $\varepsilon \gt 0$ fixed, **tends to zero** as $n \to \infty$.

## 12.3 Weak Law of Large Numbers (WLLN)

**Theorem (Weak Law of Large Numbers).** Let $X_1, X_2, \dots$ be i.i.d. random variables with finite expected value $\mu = E[X_i]$ and finite variance $\sigma^2 = V[X_i]$. Then the sample mean $\bar{X}_n$ converges in probability to $\mu$,

$$
\bar{X}_n \xrightarrow{p} \mu \qquad \text{that is,} \qquad \lim_{n \to \infty} P(|\bar{X}_n - \mu| \ge \varepsilon) = 0 \quad \text{for every } \varepsilon \gt 0
$$

For large $n$, positive and negative deviations offset each other and $\bar{X}_n$ **concentrates around $\mu$**. The theorem does not guarantee that $\bar{X}_n = \mu$ for any finite $n$, only that the probability of straying by at least $\varepsilon$ shrinks to $0$.

**Proof.** By linearity of expectation and the properties of variance for independent variables (see [9 Expected Value](09-expected-value.md) and [10 Variance, Skewness and Kurtosis](10-variance-skewness-and-kurtosis.md)),

$$
E[\bar{X}_n] = \frac{1}{n} \sum_{i=1}^{n} E[X_i] = \mu \qquad V[\bar{X}_n] = \frac{1}{n^2} \sum_{i=1}^{n} V[X_i] = \frac{\sigma^2}{n}
$$

Applying Chebyshev's inequality to $\bar{X}_n$ gives, for every $\varepsilon \gt 0$,

$$
0 \le P(|\bar{X}_n - \mu| \ge \varepsilon) \le \frac{V[\bar{X}_n]}{\varepsilon^2} = \frac{\sigma^2}{n \varepsilon^2} \xrightarrow{n \to \infty} 0
$$

Hence $\lim_{n \to \infty} P(|\bar X_n - \mu| \ge \varepsilon) = 0$, or equivalently $\lim_{n \to \infty} P(|\bar X_n - \mu| \lt \varepsilon) = 1$, so $\bar X_n \xrightarrow{p} \mu$. $\blacksquare$

### Intuition with a Fair Coin

Toss a fair coin $n$ times with $X_i = 1$ for heads and $X_i = 0$ for tails, so $\mu = 0.5$ and $\sigma = 0.5$. The sample mean $\bar{X}_n$ is the observed proportion of heads, with standard deviation $\sigma[\bar{X}_n] = \frac{0.5}{\sqrt{n}}$.

For a tolerance of $\varepsilon = 0.05$, the table below gives the probability that the proportion of heads lands outside $(0.45, 0.55)$.

| Number of tosses ($n$) | Heads outside $(0.45, 0.55)$ | $\sigma[\bar{X}_n]$ | $P(\|\bar{X}_n - 0.5\| \ge 0.05)$ |
| --- | --- | --- | --- |
| $50$ | $\le 22$ or $\ge 28$ | $0.071$ | $48.0\%$ |
| $100$ | $\le 45$ or $\ge 55$ | $0.050$ | $36.8\%$ |
| $1000$ | $\le 450$ or $\ge 550$ | $0.016$ | $0.17\%$ |

With $50$ tosses, missing the band happens almost half the time. With $100$ tosses it drops to about a third, and with $1000$ tosses it happens less than $1$ in $500$ runs. This happens not because the coin remembers past streaks, but because random fluctuations in the head count grow like $\sqrt{n}$ while the denominator grows like $n$, diluting them as $n$ increases.

## 12.4 Almost Sure Convergence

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

## 12.5 Kolmogorov's Theorem

**Definition (integrability).** A random variable $X$ is **integrable** if $E[|X|] \lt \infty$ (see [9 Expected Value](09-expected-value.md)).

**Theorem (Kolmogorov).** Let $\lbrace X_n \rbrace_{n=1}^{\infty}$ be i.i.d. random variables and define the partial sum $S_n = X_1 + \dots + X_n$, so that $\frac{S_n}{n} = \bar{X}_n$. Then there exists $\mu \in \mathbb{R}$ such that

$$
\frac{S_n}{n} \xrightarrow{\text{a.s.}} \mu \qquad \text{if and only if} \qquad X_n \text{ is integrable}
$$

and, in that case, $E[X_n] = \mu$.

Unlike the Chebyshev proof of the WLLN, Kolmogorov's theorem does not require a finite variance $\sigma^2$. Integrability ($E[|X_n|] \lt \infty$) is both sufficient and necessary for $\frac{S_n}{n}$ to converge almost surely to a finite constant. Because almost sure convergence implies convergence in probability, it also gives the WLLN under integrability alone.

## 12.6 Strong Law of Large Numbers (SLLN)

Kolmogorov's theorem gives the **Strong Law of Large Numbers (SLLN)**. It states that for **almost every trajectory $\omega \in \Omega$**, the sample mean converges to the expected value $\mu$,

$$
\lim_{n \to \infty} \frac{X_1(\omega) + X_2(\omega) + \dots + X_n(\omega)}{n} = \mu
$$

Here a **trajectory** is one complete realization of the sequence of trials, such as one infinite sequence of coin tosses. This provides the mathematical justification for the intuitive idea that the average of many independent observations approaches the expected value.

## 12.7 Difference between WLLN and SLLN

Both laws are statements about subsets of the sample space $\Omega$, and both take $n \to \infty$, but they apply the limit in different places.

- **WLLN (limit outside $P$).** We look at a **sequence of sets** $A_n = \lbrace \omega \in \Omega : |\bar{X}_n(\omega) - \mu| \ge \varepsilon \rbrace$, one for each $n$, and require their probabilities $P(A_n)$ to go to $0$ as $n \to \infty$. At any single large $n$, being far from $\mu$ is unlikely, but convergence in probability alone does not track which trajectories fall inside $A_n$ from one step to the next.
- **SLLN (limit inside $P$).** We look at **one single set** of trajectories $C = \lbrace \omega \in \Omega : \lim_{n \to \infty} \bar{X}_n(\omega) = \mu \rbrace \subseteq \Omega$, and require $P(C) = 1$. For almost every individual trajectory $\omega$, the sample mean eventually enters any narrow band around $\mu$ and stays inside it forever.

### Counterexample (the Typewriter Sequence)

To see why convergence in probability does not imply almost sure convergence, take the sample space $\Omega = [0, 1]$ with the uniform probability measure (length), and define a sequence of indicator random variables $X_1, X_2, \dots$ that equal $1$ on a shrinking window that sweeps across $[0, 1]$ over and over, and $0$ everywhere else.

- Sweep $1$ (width $1$) has $X_1 = \mathbf 1_{[0, 1]}$.
- Sweep $2$ (width $\frac{1}{2}$) has $X_2 = \mathbf 1_{[0, 1/2]}$ and $X_3 = \mathbf 1_{[1/2, 1]}$.
- Sweep $3$ (width $\frac{1}{3}$) has $X_4 = \mathbf 1_{[0, 1/3]}$, $X_5 = \mathbf 1_{[1/3, 2/3]}$, and $X_6 = \mathbf 1_{[2/3, 1]}$.
- Sweep $k$ (width $\frac{1}{k}$) sweeps across $[0, 1]$ in $k$ consecutive subintervals of length $\frac{1}{k}$, and the process repeats forever.

![](Attachments/typewriter-sequence.svg)

This sequence behaves in two opposite ways.

- **It converges in probability to $0$.** For any $\varepsilon \in (0, 1)$, the event $\lbrace |X_n - 0| \ge \varepsilon \rbrace$ is simply the active subinterval of width $\frac{1}{k}$, so $P(|X_n - 0| \ge \varepsilon) = \frac{1}{k} \to 0$ as $n \to \infty$.
- **It fails almost sure convergence everywhere.** Pick any outcome $\omega_0 \in [0, 1]$. Because every sweep covers the entire interval $[0, 1]$, the window crosses $\omega_0$ once per sweep forever, so $X_n(\omega_0)$ equals $1$ infinitely often and $0$ infinitely often. The sequence $X_n(\omega_0)$ never converges for any $\omega_0 \in [0, 1]$, so $P(\lbrace \omega : \lim_{n \to \infty} X_n(\omega) = 0 \rbrace) = 0$.

Different outcomes simply take turns being inside the shrinking "bad set" forever. Almost sure convergence (and therefore the SLLN) is strictly stronger because it rules this out. Therefore,

$$
X_n \xrightarrow{p} X \quad \nRightarrow \quad X_n \xrightarrow{\text{a.s.}} X
$$

## 12.8 Convergence in Distribution (Weak Convergence)

**Definition (convergence in distribution).** Let $X_1, X_2, \dots$ be a sequence of random variables with cumulative distribution functions $F_{X_1}, F_{X_2}, \dots$, and let $X$ be a random variable with distribution function $F_X$ (see [6 Distribution Functions](06-distribution-functions.md)). We say that $X_n$ **converges in distribution** to $X$, and write $X_n \xrightarrow{d} X$ as $n \to \infty$, if

$$
\lim_{n \to \infty} F_{X_n}(x) = F_X(x)
$$

at every point $x \in \mathbb{R}$ where $F_X$ is continuous.

Requiring convergence only at continuity points of $F_X$ avoids technical mismatches at jumps.

Unlike almost sure convergence and convergence in probability, convergence in distribution only compares the shapes of the distributions $F_{X_n}$ and $F_X$, not how close $X_n(\omega)$ and $X(\omega)$ are at each outcome $\omega$. The random variables do not even need to live on the same probability space.

It is the weakest of the three modes of convergence, forming the hierarchy

$$
X_n \xrightarrow{\text{a.s.}} X \quad \Rightarrow \quad X_n \xrightarrow{p} X \quad \Rightarrow \quad X_n \xrightarrow{d} X
$$

None of the reverse implications hold in general, with one useful exception. When the limit is a **constant** $c \in \mathbb{R}$, convergence in distribution and convergence in probability are equivalent ($X_n \xrightarrow{d} c \iff X_n \xrightarrow{p} c$).

> [!NOTE]
> **Key idea**
>
> At every continuity point $x$ of $F_X$, convergence in distribution says that
>
> $$
> \lim_{n \to \infty} P(X_n \le x) = P(X \le x) = P(X \in (-\infty, x])
> $$
>
> In other words, for such sets, the probability that $X_n$ falls in the set converges to the probability that $X$ falls in the set. This convergence is **weaker** than convergence in probability.

## 12.9 Characteristic Function

**Definition (characteristic function).** Let $X$ be a random variable. Its **characteristic function** $\varphi_X : \mathbb{R} \to \mathbb{C}$ is defined for every $t \in \mathbb{R}$ by

$$
\varphi_X(t) = E[e^{itX}] = E[\cos(tX)] + i E[\sin(tX)]
$$

If $X$ is continuous with density $f_X$, then $\varphi_X$ coincides with the **Fourier transform** of $f_X$,

$$
\varphi_X(t) = \int_{-\infty}^{\infty} e^{itx} f_X(x) dx
$$

For a discrete random variable with probabilities $p_k = P(X = x_k)$, the integral becomes the sum $\varphi_X(t) = \sum_k e^{itx_k} p_k$.

Because $|e^{itx}| = \sqrt{\cos^2(tx) + \sin^2(tx)} = 1$ for all $t, x \in \mathbb{R}$, three immediate properties hold for **every** random variable $X$.

- **Existence.** $\varphi_X(t)$ always exists and is finite for every $t \in \mathbb{R}$, unlike the moment generating function $M_X(t) = E[e^{tX}]$ (see [9 Expected Value](09-expected-value.md)), which can diverge.
- **Value at zero.** $\varphi_X(0) = E[e^0] = 1$.
- **Boundedness.** $|\varphi_X(t)| \le E[|e^{itX}|] = 1$ for every $t \in \mathbb{R}$.

Beyond these immediate properties, the characteristic function satisfies four fundamental properties.

- **Uniqueness.** $\varphi_X$ uniquely determines the distribution of $X$. If $\varphi_X(t) = \varphi_Y(t)$ for all $t \in \mathbb{R}$, then $X \stackrel{d}{=} Y$.
- **Kac's theorem (independence).** $X$ and $Y$ are independent if and only if $\varphi_{(X, Y)}(t_1, t_2) = \varphi_X(t_1) \varphi_Y(t_2)$ for all $t_1, t_2 \in \mathbb{R}$. Setting $t_1 = t_2 = t$ gives $\varphi_{X + Y}(t) = \varphi_X(t) \varphi_Y(t)$ for independent variables.
- **Translation and scale.** For any constants $a, b \in \mathbb{R}$, $\varphi_{aX + b}(t) = e^{itb} \varphi_X(at)$.
- **Relation with moments.** When the $k$-th moment $E[|X|^k] \lt \infty$ exists, $\varphi_X^{(k)}(0) = i^k E[X^k]$.

**Example (normal distribution).** If $X \sim N(\mu, \sigma^2)$, its characteristic function is

$$
\varphi_X(t) = e^{it\mu - \frac{t^2}{2}\sigma^2}
$$

In particular, for a standard normal variable $Z \sim N(0, 1)$, $\varphi_Z(t) = e^{-\frac{t^2}{2}}$.

## 12.10 Lévy-Cramér Continuity Theorem

**Theorem (Lévy-Cramér Continuity Theorem).** Let $X_1, X_2, \dots$ be a sequence of random variables and $X$ be a random variable, with characteristic functions $\varphi_n$ and $\varphi$ respectively. Then

$$
X_n \xrightarrow{d} X \qquad \text{if and only if} \qquad \lim_{n \to \infty} \varphi_n(t) = \varphi(t) \quad \text{for every } t \in \mathbb{R}
$$

This theorem turns convergence in distribution into an ordinary pointwise limit of functions. That is especially useful for sums of independent random variables, because the characteristic function of a sum is simply the product of the individual characteristic functions, $\varphi_{X + Y}(t) = \varphi_X(t) \varphi_Y(t)$. Instead of computing distribution functions of sums directly, we can check that their characteristic functions converge to $\varphi(t)$ for every $t \in \mathbb{R}$.

## 12.11 Weak Convergence for Random Vectors

The Lévy-Cramér continuity theorem lets us extend weak convergence directly to **random vectors** in $\mathbb{R}^k$ (see [8 Multivariable Distributions](08-multivariable-distributions.md)). The **characteristic function** of a random vector $X = (X_1, \dots, X_k) \in \mathbb{R}^k$ is

$$
\varphi_X(t) = E[e^{i \langle t, X \rangle}]
$$

where $t = (t_1, \dots, t_k) \in \mathbb{R}^k$ and $\langle t, X \rangle = t_1 X_1 + \dots + t_k X_k$ is the dot product of $t$ and $X$.

**Definition (weak convergence for random vectors).** A sequence of random vectors $X_n \in \mathbb{R}^k$ **converges in distribution** to a random vector $X \in \mathbb{R}^k$, written $X_n \xrightarrow{d} X$ as $n \to \infty$, if

$$
\lim_{n \to \infty} \varphi_{X_n}(t) = \varphi_X(t) \qquad \text{for every } t \in \mathbb{R}^k
$$


