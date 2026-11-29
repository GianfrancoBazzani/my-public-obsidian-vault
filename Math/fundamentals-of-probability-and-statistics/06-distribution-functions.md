# 6 Distribution Functions

## 6.1 Distribution Functions and Lebesgue-Stieltjes Measures

### 6.1.1 Lebesgue-Stieltjes Measure

A measure $\mu$ on $\mathbb{R}$ is a **Lebesgue-Stieltjes measure** if it has two properties.

- **Finite on bounded sets.** $\mu(I) < \infty$ for every bounded set $I \subset \mathbb{R}$.
- **Complete.** Every subset of a set of measure zero is measurable, that is, it is in the σ-algebra.

In symbols, the second property says that if $N \in \Sigma$, $\mu(N) = 0$ and $A \subseteq N$, then $A \in \Sigma$ and $\mu(A) = 0$.

### 6.1.2 Distribution Function of a Lebesgue-Stieltjes Measure

**Theorem.** Let $\mu$ be a Lebesgue-Stieltjes measure on $\mathbb{R}$. Define the function $F : \mathbb{R} \to \mathbb{R}$ by

$$
F(b) - F(a) = \mu((a, b]) \quad \text{for all } a, b \in \mathbb{R} \text{ with } a < b
$$

Then $F$ is a **distribution function** associated with the measure $\mu$. Thus it is equivalent to work with the original measure $\mu$ or with $F$.

The distribution function is also called the **cumulative distribution function** (CDF), because $F(x)$ gives the probability accumulated up to $x$. In this note, "distribution function" always means the CDF. It is not the probability mass function (PMF) of a discrete distribution or the probability density function (PDF) of a continuous distribution. These are different functions that come from $F$ (see 6.2.2 and 6.2.3).

As a distribution function, $F$ has the following properties.

**Increasing (non-decreasing)**

$$
x_1 < x_2 \Rightarrow F(x_1) \le F(x_2)
$$

This follows from $F(x_2) - F(x_1) = \mu((x_1, x_2]) \ge 0$. The inequality is not strict, because $\mu((x_1, x_2])$ can be $0$.

Thus, when $F$ accumulates probability from left to right, the accumulated probability increases or stays constant, and it never decreases.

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

This property is specific to probability measures. A general Lebesgue-Stieltjes measure can have $\mu(\mathbb{R}) = \infty$, such as the length $\lambda$, with $F(x) = x$. If $\mu = P$ is a probability measure, then $F(x) = P((-\infty, x])$. When $x \to -\infty$, the sets $(-\infty, x]$ decrease to $\emptyset$, so $F(x) \to P(\emptyset) = 0$. When $x \to \infty$, they increase to $\mathbb{R}$, so $F(x) \to P(\mathbb{R}) = 1$.

Thus, if we include all the values of $\mathbb{R}$, the maximum probability that $F$ can accumulate is $1$, which $F$ approaches when $x \to \infty$.

### 6.1.3 Distribution Function of a Probability Measure

**Theorem.** Every probability measure $P_F$ on $\mathbb{R}$ has an associated distribution function $F$ such that

$$
F(x) = P_F((-\infty, x]) \quad \text{for all } x \in \mathbb{R}
$$

Also, this relation is a **one-to-one correspondence** (a bijection). Each probability measure gives exactly one distribution function, and each function $F$ with the three properties of 6.1.2 gives exactly one probability measure $P_F$. Thus we can describe a probability measure on $\mathbb{R}$ only with its distribution function.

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

The mixture has the three properties of 6.1.2. A sum of non-decreasing functions with positive weights is non-decreasing, and a finite sum of right-continuous functions is right-continuous. At $-\infty$ every $F_i$ goes to $0$, so the mixture goes to $0$. At $\infty$ every $F_i$ goes to $1$, so the mixture goes to $\alpha_1 + \alpha_2 + \dots + \alpha_n = 1$.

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

In fact, $F$ is a mixture (see 6.1.4) of two distribution functions.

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

Each $P(x_n)$ is the size of the jump of $F$ at $x_n$, so $F$ is a step function that increases only at the points of $D$. Thus $F = F_d$ in the decomposition of 6.2.1, with $\alpha = 1$, and $\sum_{n \in I} P(x_n) = 1$.

The PMF and the distribution function are different functions. The PMF $P(x_n)$ gives the probability of one point, and the CDF $F(x)$ adds the values of the PMF up to $x$.

### 6.2.3 Absolutely Continuous Distribution Function

**Definition (absolutely continuous distribution function).** A distribution function $F$ is **absolutely continuous** if there is an integrable function $f \ge 0$ such that

$$
F(x) = \int_{-\infty}^{x} f(t) \ dt \quad \text{for all } x \in \mathbb{R}
$$

In this case, $f$ is the **probability density function** (PDF), and

$$
\int_{-\infty}^{\infty} f(t) \ dt = 1
$$

At each point $x$ where $f$ is continuous, $f(x) = F'(x)$. Thus the PDF is the derivative of the CDF, and the CDF is the integral of the PDF.

$F$ has no jumps, so each point has probability $P(\lbrace x \rbrace) = F(x) - F(x^-) = 0$. Thus $F = F_c$ in the decomposition of 6.2.1, with $\alpha = 0$, and the four intervals with ends $a < b$ have the same probability (see 6.1.3).

$$
P((a, b]) = P((a, b)) = P([a, b]) = P([a, b)) = F(b) - F(a) = \int_{a}^{b} f(t) \ dt
$$

The value $f(x)$ is a density, not a probability, so it can be larger than $1$. For example, the uniform distribution on $[0, 1/2]$ has $f(x) = 2$ on that interval. A probability comes only from the integral of $f$ over a set.

The name "continuous distribution" usually means an absolutely continuous one. A continuous $F$ is not always absolutely continuous, because the Cantor function is continuous but has no density (see 6.2.1).

The PDF and the distribution function are different functions. The PDF $f(x)$ gives the density at $x$, and the CDF $F(x)$ integrates the PDF up to $x$.
