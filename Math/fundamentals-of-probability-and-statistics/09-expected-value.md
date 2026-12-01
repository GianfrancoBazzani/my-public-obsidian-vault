# 9 Expected Value

## 9.1 Population Moments

In the study of a random variable $X$, the most useful information is in a few **essential features** of its distribution, such as its central value and the spread of its values around this center.

**Population moments** are the numbers that measure these features. Each one gives information about the population that the distribution of $X$ describes.

> [!NOTE]
> **Population and sample**
>
> A population moment is a fixed number that comes from the distribution of $X$. A sample moment comes from $n$ observed values $x_1, \dots, x_n$, such as the sample mean, or average, $\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i$. It changes from one sample to another, and we use it to estimate the population moment.

## 9.2 Expected Value

The **expected value** $E[X]$, also called the mathematical expectation or the mean $\mu$, is the most important moment.

### 9.2.1 Center of Gravity

The expected value has an intuitive interpretation, which is the center of gravity of a set of masses in physics.

**Definition (center of gravity).** For $n$ particles on a line, with the positions $x_i$, the individual masses $m_i$ and the total mass $M = m_1 + \dots + m_n$, the **center of gravity**, or center of mass, is

$$
x_G = \sum_{i=1}^{n} x_i \frac{m_i}{M}
$$

Each position has the weight $\frac{m_i}{M}$, which is the fraction of the total mass at that position. The center of gravity is the equilibrium point, or balance point, of the line, and the heavier particles pull it nearer to their positions.

### 9.2.2 Expected Value of a Discrete Random Variable

**Definition (expected value of a discrete random variable).** Let $X$ be a one-dimensional discrete random variable with the support $\lbrace x_1, \dots, x_n \rbrace$ and the probabilities $p_i = P(X = x_i)$ at these points, with $p_1 + \dots + p_n = 1$. The **expected value** of $X$ is

$$
E[X] = \sum_{i=1}^{n} x_i p_i
$$

This is the formula of the center of gravity, with the probabilities $p_i$ as the masses and the total mass $M = 1$. Thus $E[X]$ is the **equilibrium point** of the distribution of $X$ on the real line. This physical interpretation is also the reason for the name **probability mass function** (PMF) of a discrete distribution (see [6 Distribution Functions](06-distribution-functions.md)), because the PMF gives the mass of probability $p_i$ at each point $x_i$. For example, for a fair die, $x_i = i$ and $p_i = \frac{1}{6}$, so $E[X] = \sum_{i=1}^{6} i \cdot \frac{1}{6} = 3.5$, which is the center of six equal masses at the points $1, \dots, 6$.

If the support is countably infinite, the sum becomes a series. If $X$ is continuous, the sum becomes an integral, and the probabilities become the density $f(x)$.

$$
E[X] = \sum_{i=1}^{\infty} x_i p_i \qquad E[X] = \int_{-\infty}^{\infty} x f(x) dx
$$

These formulas apply only when the same series or integral with $|x_i|$ or $|x|$ in place of $x_i$ or $x$ is finite.

> [!NOTE]
> **The expected value is not the average**
>
> Both $E[X]$ and the average $\bar{x}$ are called the mean, which causes many misunderstandings. $E[X]$ is a population moment, but $\bar{x}$ is a sample moment. For example, 10 rolls of a fair die can give $\bar{x} = 4.1$, but $E[X]$ is always $3.5$. $E[X]$ is also not always a possible value of $X$, because no roll gives $3.5$, so it is not the value that we expect in one observation. The average of $n$ independent observations approaches $E[X]$ when $n$ becomes very large, which is the law of large numbers.

### 9.2.3 Expected Value of a Transformation

Sometimes we do not want the expected value of $X$, but the expected value of a measurable transformation $Y = g(X)$, such as its square $X^2$ or its fifth root $\sqrt[5]{X}$.

The long way is to find the distribution of $Y$ first (see [7 Random Variables](07-random-variables.md)), and then apply the definition of the expected value to $Y$.

As a consequence of the change of variables theorem, there is a shorter way, which is also called the law of the unconscious statistician.

**Proposition (expected value of a transformation).** If $X$ is discrete, with the probabilities $p_i$ at the points $x_i$ of its support, or continuous, with the density $f(x)$, then

$$
E[g(X)] = \sum_{i} g(x_i) p_i \qquad E[g(X)] = \int_{-\infty}^{\infty} g(x) f(x) dx
$$

when the same sum or integral with $|g(x_i)|$ or $|g(x)|$ in place of $g(x_i)$ or $g(x)$ is finite.

This proposition gives two key advantages.

- **First advantage.** We use the PMF or the density of $X$, so we do not need to find the distribution of $Y = g(X)$.
- **Second advantage.** We sum or integrate over the support of $X$, so we do not need to find the support of $Y$, at least for the calculation of $E[Y]$.

For example, for a fair die, $E[X^2] = \sum_{i=1}^{6} i^2 \cdot \frac{1}{6} = \frac{91}{6} \approx 15.17$. We use the probabilities $\frac{1}{6}$ and the support $\lbrace 1, \dots, 6 \rbrace$ of $X$, not the PMF and the support $\lbrace 1, 4, 9, 16, 25, 36 \rbrace$ of $X^2$.

## 9.3 Properties of the Expectation Operator

The expectation operator $E$ maps each random variable $X$ to the number $E[X]$. It has good properties, and most of them come from the properties of the sum and the integral that define it, such as linearity.

### 9.3.1 Linearity

**Property (linearity).** If $X$ and $Y$ are two random variables with finite expected values, then

$$
E[aX + bY] = aE[X] + bE[Y] \quad \forall a, b \in \mathbb{R}
$$

$X$ and $Y$ do not have to be independent. For example, for two fair dice $X$ and $Y$, $E[X + Y] = 3.5 + 3.5 = 7$, and the result is the same for $Y = X$, because $E[2X] = 2 \cdot 3.5 = 7$.

### 9.3.2 Monotonicity

**Property (monotonicity).** If $X \le Y$, which means $X(\omega) \le Y(\omega)$ for each outcome $\omega \in \Omega$, then $E[X] \le E[Y]$.

The reason is that $Y - X \ge 0$, so linearity and non-negativity (see 9.3.3) give $E[Y] - E[X] = E[Y - X] \ge 0$.

### 9.3.3 Non-Negativity

**Property (non-negativity).** If $X \ge 0$, then $E[X] \ge 0$.

All the masses are at non-negative positions, so their center of gravity (see 9.2.1) is also non-negative.

### 9.3.4 Absolute Convergence

**Property (absolute convergence).** $E[X]$ exists and is finite if and only if $E[|X|] < \infty$, which means that the sum or the integral that defines $E[X]$ converges absolutely.

$$
\sum_i |x_i| p_i < \infty \qquad \int_{-\infty}^{\infty} |x| f(x) dx < \infty
$$

This is the condition of the formulas in 9.2.2. For example, the Cauchy distribution has $\int_{-\infty}^{\infty} |x| f(x) dx = \infty$, so it has no expected value (see [6 Distribution Functions](06-distribution-functions.md)).

### 9.3.5 Triangle Inequality

**Property (triangle inequality).** $|E[X]| \le E[|X|]$.

The reason is that $-|X| \le X \le |X|$, so monotonicity and linearity give $-E[|X|] \le E[X] \le E[|X|]$. For example, if $X$ is $-1$ or $1$ with the probability $\frac{1}{2}$ each, then $|E[X]| = 0$ but $E[|X|] = 1$, because the positive and the negative values cancel in $E[X]$ but not in $E[|X|]$.

### 9.3.6 Independence

**Property (independence).** If $X$ and $Y$ are independent random variables with finite expected values, then

$$
E[XY] = E[X] E[Y]
$$

For discrete $X$ and $Y$, independence gives $p(x, y) = p_X(x) p_Y(y)$, so the double sum for $E[XY]$ splits into two sums.

$$
E[XY] = \sum_x \sum_y x y p_X(x) p_Y(y) = \sum_x x p_X(x) \sum_y y p_Y(y) = E[X] E[Y]
$$

Unlike linearity, this property needs independence, as the example of section 8.7 in [8 Multivariable Distributions](08-multivariable-distributions.md) shows. The converse is false. For example, if $X$ is uniform on $\lbrace -1, 0, 1 \rbrace$ and $Y = X^2$, then $E[XY] = E[X^3] = 0 = E[X] E[Y]$, but $Y$ depends on $X$.

### 9.3.7 Constants

**Property (constants).** If $c \in \mathbb{R}$, then $E[c] = c$.

A constant $c$ is a random variable with the single value $c$ and the probability $1$, so $E[c] = c \cdot 1 = c$. In particular, $E[\mu] = \mu$, because the mean $\mu = E[X]$ is a constant.

## 9.4 Moments About the Origin and About the Mean

Each moment is the expected value of a power, which is a transformation of $X$ (see 9.2.3). The power has its center at the origin $0$ or at the mean $\mu$, which gives the two types of moments.

The two types are related. For example, the variance is a moment about the mean, but it also has the famous expression $V[X] = E[X^2] - (E[X])^2$ with only moments about the origin. The **König–Huygens–Steiner theorem** gives the general relation between the two types, and it explains this expression (see 9.4.3).

### 9.4.1 Moments About the Origin

**Definition (moments about the origin).** Let $X$ be a continuous random variable with the support $C_X$ and the density $f(x)$, and let $k \in \mathbb{N} \cup \lbrace 0 \rbrace$. The **moment of order $k$ about the origin** of $X$, also called the raw moment, is

$$
\alpha_k = E[X^k] = \int_{C_X} x^k f(x) dx
$$

The integral is over $C_X$ only, because $f(x) = 0$ outside the support. For a discrete $X$, the definition is the same with a sum in place of the integral, $\alpha_k = \sum_i x_i^k p_i$. The moment $\alpha_k$ exists only if $E[|X|^k]$ is finite (see 9.3.4).

For $k = 0$, $\alpha_0 = E[1] = 1$ for every $X$, and for $k = 1$, $\alpha_1 = E[X] = \mu$ is the mean. For example, for a fair die, $\alpha_1 = 3.5$ and $\alpha_2 = \frac{91}{6}$ (see 9.2.3).

**Laplace transform.** All the moments about the origin also come from one function, the Laplace–Stieltjes transform of $X$.

$$
\mathcal{L}\lbrace f(x) \rbrace(s) = \int_{C_X} e^{-sx} f(x) dx = E[e^{-sX}], \quad \text{Re}(s) > 0
$$

It is a Laplace–Stieltjes transform, because it is the integral $\int_{C_X} e^{-sx} dF(x)$ with the distribution function $F$, so for a discrete $X$ it is the sum $\sum_i e^{-s x_i} p_i$. For a non-negative $X$, it always exists, because $|e^{-sx}| \le 1$ for $x \ge 0$ and $\text{Re}(s) > 0$.

The derivative of order $k$ of $e^{-sx}$ with respect to $s$ is $(-x)^k e^{-sx}$, so the derivatives of the transform give the moments. For a non-negative $X$ with a finite $\alpha_k$,

$$
\frac{d^k}{ds^k} \mathcal{L}\lbrace f(x) \rbrace(s) = \int_{C_X} (-x)^k e^{-sx} f(x) dx \quad \Rightarrow \quad \alpha_k = (-1)^k \lim_{s \to 0^+} \frac{d^k}{ds^k} \mathcal{L}\lbrace f(x) \rbrace(s)
$$

The factor $(-1)^k$ corrects the sign of $-sx$, and the limit $s \to 0^+$ is necessary, because the transform is defined only for $\text{Re}(s) > 0$. The derivatives give the powers of $x$, so the transform gives the moments about the origin. For the moments about the mean, the same method uses $E[e^{-s(X - \mu)}] = e^{\mu s} \mathcal{L}\lbrace f(x) \rbrace(s)$. For example, the exponential distribution, with $f(x) = \lambda e^{-\lambda x}$ on $C_X = [0, \infty)$, has $\mathcal{L}\lbrace f(x) \rbrace(s) = \frac{\lambda}{\lambda + s}$, with the derivatives $-\frac{\lambda}{(\lambda + s)^2}$ and $\frac{2\lambda}{(\lambda + s)^3}$, so $\alpha_1 = \frac{1}{\lambda}$ and $\alpha_2 = \frac{2}{\lambda^2}$.

The transform has three advantages.

- **One integral for all the moments.** We calculate the transform one time and then only derivatives, not a new integral for each $k$.
- **Sums of independent variables.** If $X$ and $Y$ are independent, the transform of $X + Y$ is $E[e^{-sX} e^{-sY}] = E[e^{-sX}] E[e^{-sY}]$, which is the product of the two transforms, by property 9.3.6.
- **Identification of the distribution.** For a non-negative $X$, the transform determines the distribution of $X$.

The moment generating function $M(t) = E[e^{tX}]$ (see [6 Distribution Functions](06-distribution-functions.md)) is the same function with $s = -t$, and it gives $\alpha_k = M^{(k)}(0)$ with no factor $(-1)^k$. But the MGF does not always exist, even for a non-negative $X$ such as a lognormal variable, and the transform does. If $X$ also has negative values, the transform can diverge too, but the characteristic function $E[e^{itX}]$, which is a Fourier transform, always exists.

### 9.4.2 Moments About the Mean

**Definition (moments about the mean).** Let $X$ be a continuous random variable with the support $C_X$ and the density $f(x)$, and let $k \in \mathbb{N} \cup \lbrace 0 \rbrace$. The **moment of order $k$ about the mean** of $X$, also called the central moment, is

$$
\mu_k = E[(X - E[X])^k] = \int_{C_X} (x - E[X])^k f(x) dx
$$

With the mean $\mu = E[X]$, this is $\mu_k = E[(X - \mu)^k]$. For a discrete $X$, the definition is the same with a sum in place of the integral, $\mu_k = \sum_i (x_i - \mu)^k p_i$. It exists under the same condition as $\alpha_k$.

For $k = 0$, $\mu_0 = E[1] = 1$, the same as $\alpha_0$. The first central moment is always $\mu_1 = E[X - E[X]] = E[X] - E[E[X]] = E[X] - E[X] = 0$, by linearity, because $E[X]$ is a constant and $E[c] = c$ (see 9.3.1 and 9.3.7). The second central moment is the **variance** $\sigma^2 = V[X] = \mu_2$, which measures the spread of $X$ around its mean. For a fair die, $V[X] = \alpha_2 - \alpha_1^2 = \frac{91}{6} - 3.5^2 = \frac{35}{12} \approx 2.92$ (see 9.4.3).

The central moments do not change if we add a constant to $X$, so they describe the spread and the shape of the distribution, not its location.

### 9.4.3 König–Huygens–Steiner Theorem

The integrals of the moments about the mean are often more difficult than the integrals of the moments about the origin. The power $(x - \mu)^k$ needs the value of $\mu$ first, and it is a binomial in $x$. The König–Huygens–Steiner theorem gives each central moment from the moments about the origin, so we calculate only the integrals of 9.4.1.

**Theorem (König–Huygens–Steiner).** Let $X$ be a random variable with a finite $\alpha_k$. Then

$$
\mu_k = \sum_{j=0}^{k} \binom{k}{j} (-\mu)^{k-j} \alpha_j = \sum_{j=0}^{k} (-1)^{k-j} \binom{k}{j} \alpha_j \alpha_1^{k-j}
$$

**Proof.** The binomial theorem gives $(X - \mu)^k = \sum_{j=0}^{k} \binom{k}{j} X^j (-\mu)^{k-j}$. Each $(-\mu)^{k-j}$ is a constant, so linearity (see 9.3.1) gives $E[(X - \mu)^k] = \sum_{j=0}^{k} \binom{k}{j} (-\mu)^{k-j} E[X^j]$, with $E[X^j] = \alpha_j$.

For $k = 2, 3, 4$, with $\alpha_0 = 1$ and $\mu = \alpha_1$, the theorem gives

$$
\begin{aligned}
\mu_2 &= \alpha_2 - \alpha_1^2 \\
\mu_3 &= \alpha_3 - 3 \alpha_1 \alpha_2 + 2 \alpha_1^3 \\
\mu_4 &= \alpha_4 - 4 \alpha_1 \alpha_3 + 6 \alpha_1^2 \alpha_2 - 3 \alpha_1^4
\end{aligned}
$$

The case $k = 2$ is the expression $V[X] = E[X^2] - (E[X])^2$ of the variance. For example, for the exponential distribution of 9.4.1, the third derivative of the transform also gives $\alpha_3 = \frac{6}{\lambda^3}$. Thus $\mu_2 = \frac{2}{\lambda^2} - \frac{1}{\lambda^2} = \frac{1}{\lambda^2}$ and $\mu_3 = \frac{6}{\lambda^3} - 3 \cdot \frac{1}{\lambda} \cdot \frac{2}{\lambda^2} + \frac{2}{\lambda^3} = \frac{2}{\lambda^3}$, with no integral of $(x - \mu)^k$.

The name comes from mechanics. The Huygens–Steiner theorem, or parallel axis theorem, says that the moment of inertia about an axis is the moment of inertia about the center of gravity plus $M d^2$, with the distance $d$ between the two axes. With the probabilities as the masses (see 9.2.1), the same result is $E[(X - c)^2] = V[X] + (\mu - c)^2$ for each constant $c$. For $c = 0$, it is $\mu_2 = \alpha_2 - \alpha_1^2$, and it also shows that $E[(X - c)^2]$ has its minimum at $c = \mu$.
