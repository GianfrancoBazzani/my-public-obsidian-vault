# 9 Expected Value

## 9.1 Population Moments

In the study of a random variable $X$, the most useful information is in a few **essential features** of its distribution, such as its central value and the spread of its values around this center.

**Population moments** are the numbers that measure these features. Each one gives information about the population that the distribution of $X$ describes.

> [!NOTE]
> **Population and sample**
>
> A population moment is a fixed number that comes from the distribution of $X$. A sample moment comes from $n$ observed values $x_1, \dots, x_n$, such as the sample mean, or average, $\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i$. It changes from one sample to another, and we use it to estimate the population moment.

## 9.2 Expected Value

The **expected value** $E[X]$, also called the mathematical expectation or the mean $\mu$, is the most important moment. We construct all the other moments from it.

### 9.2.1 Center of Gravity

The expected value has an intuitive interpretation, which is the center of gravity of a set of masses in physics.

**Definition (center of gravity).** For $n$ particles on a line, with the positions $x_i$, the individual masses $m_i$ and the total mass $M = m_1 + \dots + m_n$, the **center of gravity**, or center of mass, is

$$
x_G = \sum_{i=1}^{n} x_i \frac{m_i}{M}
$$

Each position has the weight $\frac{m_i}{M}$, which is the fraction of the total mass at that position, so the heavier particles pull the center of gravity nearer to their positions. The center of gravity is the equilibrium point, or balance point, of the line, because $\sum_{i=1}^{n} (x_i - x_G) m_i = 0$, so the masses on the two sides of $x_G$ balance.

### 9.2.2 Definition of the Expected Value

**Definition (expected value of a discrete random variable).** Let $X$ be a one-dimensional discrete random variable with the support $\lbrace x_1, \dots, x_n \rbrace$ and the probabilities $p_i = P(X = x_i)$ at these points, with $p_1 + \dots + p_n = 1$. The **expected value** of $X$ is

$$
E[X] = \sum_{i=1}^{n} x_i p_i
$$

Each $x_i$ is a number, not an event. The event is $\lbrace X = x_i \rbrace \subseteq \Omega$, and $p_i$ is its probability.

The sum is the formula of the center of gravity, with the probabilities $p_i$ as the masses and the total mass $M = 1$. Thus $E[X]$ is the **equilibrium point** of the distribution of $X$ on the real line. This physical interpretation is also the reason for the name **probability mass function** (PMF) of a discrete distribution (see [6 Distribution Functions](06-distribution-functions.md)), because the PMF gives the mass of probability $p_i$ at each point $x_i$. For example, for a fair die, $x_i = i$ and $p_i = \frac{1}{6}$, so $E[X] = \sum_{i=1}^{6} i \cdot \frac{1}{6} = 3.5$, which is the center of six equal masses at the points $1, \dots, 6$.

If the support is countably infinite, the sum becomes a series. If $X$ is continuous, the unit mass is spread on the real line with the density $f(x)$, and the sum becomes an integral.

$$
E[X] = \sum_{i=1}^{\infty} x_i p_i \qquad E[X] = \int_{-\infty}^{\infty} x f(x) dx
$$

These formulas apply only when the same series or integral with $|x_i|$ or $|x|$ in place of $x_i$ or $x$ is finite. Both cases unify into the Lebesgue–Stieltjes integral $E[X] = \int_{-\infty}^{\infty} x dF(x)$ using the distribution function $F$.

> [!NOTE]
> **The expected value is not the average**
>
> Both $E[X]$ and the average $\bar{x}$ are called the mean, which causes many misunderstandings. $E[X]$ is a population moment, but $\bar{x}$ is a sample moment. For example, 10 rolls of a fair die can give $\bar{x} = 4.1$, but $E[X]$ is always $3.5$. $E[X]$ is also not always a possible value of $X$, because no roll gives $3.5$, so it is not the value that we expect in one observation. The average of $n$ independent observations approaches $E[X]$ when $n$ becomes very large, which is the law of large numbers.

### 9.2.3 Expected Value of a Transformation

Sometimes we do not want the expected value of $X$, but the expected value of a measurable transformation $Y = g(X)$, such as its square $X^2$ or its fifth root $\sqrt[5]{X}$. This case is frequent, because all the other moments and the expected utility in this note are expected values of transformations.

The long way is to find the distribution of $Y$ first (see [7 Random Variables](07-random-variables.md)), and then apply the definition of the expected value to $Y$.

The shorter way is the next proposition, which is also called the law of the unconscious statistician. It is a consequence of the change of variables theorem, which changes the space of integration from $\Omega$ to $\mathbb{R}$ with the induced measure $P_X$.

**Proposition (expected value of a transformation).** If $X$ is discrete, with the probabilities $p_i$ at the points $x_i$ of its support, or continuous, with the density $f(x)$, then

$$
E[g(X)] = \sum_{i} g(x_i) p_i \qquad E[g(X)] = \int_{-\infty}^{\infty} g(x) f(x) dx
$$

when the same sum or integral with $|g(x_i)|$ or $|g(x)|$ in place of $g(x_i)$ or $g(x)$ is finite.

This proposition gives two key advantages.

- **First advantage.** We use the PMF or the density of $X$, so we do not need to find the distribution of $Y = g(X)$.
- **Second advantage.** We sum or integrate over the support of $X$, so we do not need to find the support of $Y$, at least for the calculation of $E[Y]$.

For example, for a fair die and $g(x) = (x - 3.5)^2$, the proposition uses the probabilities $\frac{1}{6}$ and the support $\lbrace 1, \dots, 6 \rbrace$ of $X$.

$$
E[(X - 3.5)^2] = \sum_{i=1}^{6} (i - 3.5)^2 \cdot \frac{1}{6} = \frac{35}{12} \approx 2.92
$$

The long way first finds that $Y = (X - 3.5)^2$ has the probability $\frac{1}{3}$ at each point of its support $\lbrace 0.25, 2.25, 6.25 \rbrace$, and then gives the same value, $\frac{0.25 + 2.25 + 6.25}{3} = \frac{35}{12}$. It only groups the terms with the same value of $g(x_i)$.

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

The reason is that $Y - X \ge 0$, so linearity and non-negativity, which is the next property, give $E[Y] - E[X] = E[Y - X] \ge 0$.

### 9.3.3 Non-Negativity

**Property (non-negativity).** If $X \ge 0$, then $E[X] \ge 0$.

All the masses are at non-negative positions, so their center of gravity is also non-negative.

### 9.3.4 Absolute Convergence

**Property (absolute convergence).** $E[X]$ exists and is finite if and only if $E[|X|] < \infty$, which means that the sum or the integral that defines $E[X]$ converges absolutely.

$$
\sum_i |x_i| p_i < \infty \qquad \int_{-\infty}^{\infty} |x| f(x) dx < \infty
$$

This is the condition of the formulas in the definition of the expected value. It is necessary because a series that converges, but not absolutely, can change its sum when the order of its terms changes, and $E[X]$ must not depend on the order of the values $x_i$.

**Proof (positive and negative parts).** Write $X^+ = \max(0, X) \ge 0$ and $X^- = \max(0, -X) \ge 0$, so that $X = X^+ - X^-$ and $|X| = X^+ + X^-$. By definition, $E[X] = E[X^+] - E[X^-]$, which is finite if and only if both terms are finite. Both terms are non-negative, so this holds if and only if their sum $E[X^+] + E[X^-] = E[|X|]$ is finite. The same decomposition gives the triangle inequality below, because $|E[X^+] - E[X^-]| \le E[X^+] + E[X^-]$.

For example, the standard Cauchy distribution $f(x) = \frac{1}{\pi(1 + x^2)}$ has no expected value, although its density is symmetric about $0$ (see [6 Distribution Functions](06-distribution-functions.md)). The positive part already diverges, and by symmetry so does the negative part, so $E[X]$ would be $\infty - \infty$.

$$
\int_{0}^{\infty} \frac{x}{\pi(1 + x^2)} dx = \left[ \frac{1}{2\pi} \ln(1 + x^2) \right]_{0}^{\infty} = \infty
$$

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

Unlike linearity, this property needs independence. The dependent variables in [8 Multivariable Distributions](08-multivariable-distributions.md), with $Y$ uniform on $(0, X)$, have $E[XY] = \frac{1}{6}$ but $E[X] E[Y] = \frac{1}{8}$. The converse is false. For example, if $X$ is uniform on $\lbrace -1, 0, 1 \rbrace$ and $Y = X^2$, then $E[XY] = E[X^3] = 0 = E[X] E[Y]$, but $Y$ depends on $X$.

### 9.3.7 Constants

**Property (constants).** If $c \in \mathbb{R}$, then $E[c] = c$.

A constant $c$ is a random variable with the single value $c$ and the probability $1$, so $E[c] = c \cdot 1 = c$. In particular, $E[\mu] = \mu$, because the mean $\mu = E[X]$ is a constant.

### 9.3.8 Jensen's Inequality

**Theorem (Jensen's inequality).** If $g \colon \mathbb{R} \to \mathbb{R}$ is a convex function and both $E[X]$ and $E[g(X)]$ are finite, then

$$
g(E[X]) \le E[g(X)]
$$

If $g$ is concave, the inequality reverses, so $g(E[X]) \ge E[g(X)]$.

Immediate special cases include the triangle inequality $|E[X]| \le E[|X|]$ ($g(x) = |x|$), non-negativity of variance $(E[X])^2 \le E[X^2]$ ($g(x) = x^2$), and $E[\ln X] \le \ln E[X]$ for $X > 0$ (concave $g(x) = \ln x$, which explains risk aversion in expected utility; see 9.5.4). In practice, Jensen's inequality is why a nonlinear function of an expectation generally differs from the expectation of that function (e.g., convexity adjustments in derivative pricing).

## 9.4 Moments About the Origin and About the Mean

A moment of order $k$ is the expected value $E[(X - c)^k]$ of a power of the deviation of $X$ from a reference point $c$. The reference point is the origin $c = 0$ or the mean $c = \mu$, which gives the two types of moments. The word moment comes from mechanics, where the moment of order $k$ of a mass $m$ at the distance $d$ from a point is $d^k m$. With the probabilities as the masses, the center of gravity is a moment of order $1$ and the moment of inertia is a moment of order $2$.

The two types are related. The famous expression $V[X] = E[X^2] - (E[X])^2$ of the variance gives a moment about the mean from moments about the origin, and the **König–Huygens–Steiner theorem** gives this relation for every order.

### 9.4.1 Moments About the Origin

**Definition (moments about the origin).** Let $X$ be a continuous random variable with the support $C_X$ and the density $f(x)$, and let $k \in \mathbb{N} \cup \lbrace 0 \rbrace$. The **moment of order $k$ about the origin** of $X$, also called the raw moment, is

$$
\alpha_k = E[X^k] = \int_{C_X} x^k f(x) dx
$$

The integral is over $C_X$ only, because $f(x) = 0$ outside the support. For a discrete $X$, the definition is the same with a sum in place of the integral, $\alpha_k = \sum_i x_i^k p_i$. The moment $\alpha_k$ exists only if $E[|X|^k]$ is finite, which is the condition of absolute convergence for $X^k$.

For $k = 0$, $\alpha_0 = E[1] = 1$ for every $X$, which is the total mass, and for $k = 1$, $\alpha_1 = E[X] = \mu$ is the mean. For example, for a fair die, $\alpha_1 = 3.5$ and $\alpha_2 = \sum_{i=1}^{6} i^2 \cdot \frac{1}{6} = \frac{91}{6} \approx 15.17$.

### 9.4.2 Laplace–Stieltjes Transform

Computing $\alpha_k = \int_{C_X} x^k f(x) dx$ directly for high orders $k$ often requires repeated integration by parts. The **Laplace–Stieltjes transform** avoids this by applying an integral transform with kernel $e^{-sx}$, letting us extract all moments about the origin by differentiating one integral at $0$.

$$
\mathcal{L}\lbrace f(x) \rbrace(s) = \int_{C_X} e^{-sx} f(x) dx = E[e^{-sX}], \quad \text{Re}(s) > 0
$$

It is a Laplace–Stieltjes transform, because it is the integral $\int_{C_X} e^{-sx} dF(x)$ with the distribution function $F$, so for a discrete $X$ it is the sum $\sum_i e^{-s x_i} p_i$. For a non-negative $X$, it always exists, because $|e^{-sx}| \le 1$ for $x \ge 0$ and $\text{Re}(s) > 0$.

The derivative of order $k$ of $e^{-sx}$ with respect to $s$ is $(-x)^k e^{-sx}$, so the derivatives of the transform contain the powers of $x$. For a non-negative $X$ with a finite $\alpha_k$,

$$
\frac{d^k}{ds^k} \mathcal{L}\lbrace f(x) \rbrace(s) = \int_{C_X} (-x)^k e^{-sx} f(x) dx \quad \Rightarrow \quad \alpha_k = (-1)^k \lim_{s \to 0^+} \frac{d^k}{ds^k} \mathcal{L}\lbrace f(x) \rbrace(s)
$$

When $s \to 0^+$, the factor $e^{-sx}$ goes to $1$ and the integral goes to $(-1)^k \alpha_k$. The limit from the right is necessary, because the transform is defined only for $\text{Re}(s) > 0$.

For example, the exponential distribution, with $f(x) = \lambda e^{-\lambda x}$ on $C_X = [0, \infty)$, has $\mathcal{L}\lbrace f(x) \rbrace(s) = \frac{\lambda}{\lambda + s}$, with the derivatives $-\frac{\lambda}{(\lambda + s)^2}$ and $\frac{2\lambda}{(\lambda + s)^3}$, so $\alpha_1 = \frac{1}{\lambda}$ and $\alpha_2 = \frac{2}{\lambda^2}$.

The moment generating function $M(t) = E[e^{tX}]$ (see [6 Distribution Functions](06-distribution-functions.md)) is the same function with $s = -t$, and it gives $\alpha_k = M^{(k)}(0)$ with no factor $(-1)^k$. But the MGF does not always exist, even for a non-negative $X$ such as a lognormal variable, and the transform does.

### 9.4.3 Moments About the Mean

**Definition (moments about the mean).** Let $X$ be a continuous random variable with the support $C_X$ and the density $f(x)$, and let $k \in \mathbb{N} \cup \lbrace 0 \rbrace$. The **moment of order $k$ about the mean** of $X$, also called the central moment, is

$$
\mu_k = E[(X - E[X])^k] = \int_{C_X} (x - E[X])^k f(x) dx
$$

With the mean $\mu = E[X]$, this is $\mu_k = E[(X - \mu)^k]$. For a discrete $X$, the definition is the same with a sum in place of the integral, $\mu_k = \sum_i (x_i - \mu)^k p_i$. It exists under the same condition as $\alpha_k$.

The first three central moments have a special meaning.

- **Order 0.** $\mu_0 = E[1] = 1$, the same as $\alpha_0$.
- **Order 1.** $\mu_1 = E[X - E[X]] = E[X] - E[E[X]] = E[X] - E[X] = 0$ for every $X$, by linearity and because $E[X]$ is a constant. This is the equilibrium condition of the center of gravity. The mean is $\mu = \alpha_1$, with no index, and it is different from $\mu_1$.
- **Order 2.** $\mu_2 = E[(X - \mu)^2]$ is the **variance** $V[X] = \sigma^2$, which measures the spread of $X$ around its mean. Its square root $\sigma$ is the **standard deviation**, which has the same units as $X$.

For a fair die, $V[X] = E[(X - 3.5)^2] = \frac{35}{12} \approx 2.92$, which is the example of the expected value of a transformation.

The central moments do not change if we add a constant to $X$, so they describe the spread and the shape of the distribution, not its location.

### 9.4.4 König–Huygens–Steiner Theorem

The integrals of the moments about the mean are often more difficult than the integrals of the moments about the origin. The power $(x - \mu)^k$ needs the value of $\mu$ first, and it is a binomial in $x$. The König–Huygens–Steiner theorem gives each central moment from the moments about the origin, so we calculate only the moments $\alpha_j$.

**Theorem (König–Huygens–Steiner).** Let $X$ be a random variable with a finite $E[|X|^k]$. Then

$$
\mu_k = \sum_{j=0}^{k} \binom{k}{j} (-\alpha_1)^{k-j} \alpha_j
$$

**Proof.** With $\mu = \alpha_1$, the binomial theorem gives $(X - \mu)^k = \sum_{j=0}^{k} \binom{k}{j} X^j (-\mu)^{k-j}$. Each $(-\mu)^{k-j}$ is a constant, so linearity gives $E[(X - \mu)^k] = \sum_{j=0}^{k} \binom{k}{j} (-\mu)^{k-j} E[X^j]$, with $E[X^j] = \alpha_j$.

For $k = 2, 3, 4$, with $\alpha_0 = 1$, the theorem gives

$$
\begin{aligned}
\mu_2 &= \alpha_2 - \alpha_1^2 \\
\mu_3 &= \alpha_3 - 3 \alpha_1 \alpha_2 + 2 \alpha_1^3 \\
\mu_4 &= \alpha_4 - 4 \alpha_1 \alpha_3 + 6 \alpha_1^2 \alpha_2 - 3 \alpha_1^4
\end{aligned}
$$

The case $k = 2$ is the expression $V[X] = E[X^2] - (E[X])^2$ of the variance. For a fair die, it gives $V[X] = \frac{91}{6} - 3.5^2 = \frac{35}{12}$ again, with no deviations from the mean. For the exponential distribution, the third derivative of the transform gives $\alpha_3 = \frac{6}{\lambda^3}$, so $\mu_2 = \frac{2}{\lambda^2} - \frac{1}{\lambda^2} = \frac{1}{\lambda^2}$ and $\mu_3 = \frac{6 - 6 + 2}{\lambda^3} = \frac{2}{\lambda^3}$, with no integral of $(x - \mu)^k$.

The name of the theorem also comes from mechanics. The Huygens–Steiner theorem, or parallel axis theorem, says that the moment of inertia about an axis is the moment of inertia about the parallel axis through the center of gravity plus $M d^2$, with the distance $d$ between the two axes. With the probabilities as the masses, the same result is $E[(X - c)^2] = V[X] + (\mu - c)^2$ for each reference point $c$. For $c = 0$, it is $\alpha_2 = \mu_2 + \alpha_1^2$, which is the case $k = 2$, and it also shows that $E[(X - c)^2]$ has its minimum at $c = \mu$.

## 9.5 Applications of the Expected Value

### 9.5.1 Fair Price of a Game

In a game of chance, the gain $X$ of a player is a random variable, and the player pays a price $c$ to play. The net gain is $X - c$, and $E[X - c] = E[X] - c$ by linearity and the property of constants. The game is **fair** if $E[X - c] = 0$, so the **fair price** of the game is $c = E[X]$. If the player plays many times, the average net gain approaches $E[X] - c$ by the law of large numbers. Thus the player wins on average only if $c < E[X]$, and loses on average if $c > E[X]$.

For example, a European roulette wheel has 18 red, 18 black and 1 green pocket. A bet of 1 euro on red wins 1 euro with probability $\frac{18}{37}$ and loses 1 euro with probability $\frac{19}{37}$. The expected net gain is $\frac{18}{37} - \frac{19}{37} = -\frac{1}{37} \approx -0.027$ euros for each euro, so the game is not fair, and the casino wins on average.

### 9.5.2 St. Petersburg Paradox

**Definition (St. Petersburg game).** An agent can pay an amount of money to play a game. In the game, we toss a fair coin again and again until it shows heads. If heads comes at the first toss, the agent wins $2$ euros, if it comes at the second toss, $2^2$ euros, and if it comes at toss $n$, $2^n$ euros. What is the maximum amount that the agent is willing to pay to play?

Let $N$ be the number of the toss with the first heads. The tosses are independent, so $P(N = n) = \left(\frac{1}{2}\right)^n$ for $n = 1, 2, \dots$, which is the geometric distribution with $p = \frac{1}{2}$ (see [6 Distribution Functions](06-distribution-functions.md)). The gain is the transformation $X = 2^N$, so

$$
E[X] = \sum_{n=1}^{\infty} 2^n \left(\frac{1}{2}\right)^n = \sum_{n=1}^{\infty} 1 = \infty
$$

Each possible toss adds 1 euro to the expected value, so $X$ has no finite expected value. Every price $c$ is less than $E[X]$, so by the rule of the fair price, the agent must accept any price, even 1 million euros. But real people pay only a small amount, because the gain is usually small. The gain is $2$ euros with probability $\frac{1}{2}$, and it is at most $8$ euros with probability $\frac{7}{8}$. This contradiction between the expected value and the real decisions of people is the **St. Petersburg paradox**.

### 9.5.3 Utility Function

The St. Petersburg paradox shows that the expected value of the money is not always a good rule for a decision. A new method uses the **utility function**, which comes from a preference relation of the agent.

**Preference relation.** Let $\mathcal{X}$ be a set of alternatives, for example amounts of money or bundles of goods. A **preference relation** $\preceq$ on $\mathcal{X}$ is a binary relation, where $x \preceq y$ means that the agent prefers $y$ to $x$ or is indifferent between them. In economics, the preferences are **rational**, which means that they have two properties.

- **Completeness.** For all $x, y \in \mathcal{X}$, $x \preceq y$ or $y \preceq x$, so the agent can always compare two alternatives.
- **Transitivity.** If $x \preceq y$ and $y \preceq z$, then $x \preceq z$.

The pair $(\mathcal{X}, \preceq)$ contains a comparison for each pair of alternatives. A utility function condenses all of them in one number for each alternative.

**Definition (utility function).** A **utility function** for $(\mathcal{X}, \preceq)$ is a function $u \colon \mathcal{X} \to \mathbb{R}$ such that, for all $x, y \in \mathcal{X}$,

$$
x \preceq y \iff u(x) \le u(y)
$$

A utility function exists only under certain conditions. Rational preferences are sufficient if $\mathcal{X}$ is finite or countable. If $\mathcal{X} \subseteq \mathbb{R}^n$, rational preferences are sufficient when they are also continuous, which is Debreu's theorem. Arrow and Hahn proved the same result with a direct construction of $u$, under more conditions that include the convexity of $\mathcal{X}$. Without continuity, the result can fail. For example, the lexicographic order on $\mathbb{R}^2$ is rational, but it is not continuous and no utility function represents it.

**Indifference curves.** Usually $u$ is defined at least on $\mathbb{R}^2$, with the quantities $x_1$ and $x_2$ of two goods. If we cut the surface of $u$ with planes parallel to the $x_1 x_2$ plane, which gives the condition $u(x_1, x_2) = k$, we get the **indifference curves**. Each curve is the set of the bundles that give the same utility $k$, so the agent is indifferent between them. In $\mathbb{R}^n$, the same cut uses hyperplanes.

### 9.5.4 Expected Utility

Until now, the agent chooses an alternative with certainty. But an alternative can be uncertain, if the agent gets it only with a probability. The **expected utility theory** applies the expected value to this case.

**Definition (simple lottery).** Let $x_1, \dots, x_n$ be the alternatives in $\mathcal{X}$. A **simple lottery** $L$ is a probability distribution on these alternatives, which is a list of probabilities $p_1, \dots, p_n$ with $p_1 + \dots + p_n = 1$, where $p_i$ is the probability that the alternative $x_i$ occurs.

**Definition (von Neumann–Morgenstern expected utility).** The **expected utility** of a lottery $L$ is the sum of the utilities of the alternatives, each one multiplied by its probability.

$$
u(L) = u(x_1) p_1 + \dots + u(x_n) p_n = \sum_{j=1}^{n} u(x_j) p_j
$$

If $X$ is the alternative that occurs, $u(L) = E[u(X)]$ is the expected value of the transformation $u(X)$. The agent prefers the lottery with the larger expected utility. If the alternatives are amounts of money and $u(x) = x$, the expected utility is the expected value of the money, so the rule of the fair price is a special case.

**Equivalent utility functions.** Two utility functions are equivalent if they give the same order of the alternatives. Under certainty, every strictly increasing transformation of $u$ gives an equivalent function. For example, $u(x)$, $\log u(x)$ with $u > 0$, and $e^{u(x) + 3}$ are equivalent, because $t \mapsto \log t$ and $t \mapsto e^{t + 3}$ are strictly increasing. For an expected utility, only one type of transformation keeps the order of the lotteries, which is the **positive affine transformation**, also called the positive linear transformation.

**Theorem (equivalence of expected utility functions).** Let $u(L)$ and $v(L)$ be two expected utility functions on the same lotteries. Then $u$ and $v$ are equivalent if and only if, for two constants $a$ and $b$,

$$
v(L) = a u(L) + b, \quad a > 0
$$

A positive affine transformation keeps the order, because linearity gives $E[a u(X) + b] = a E[u(X)] + b$. For example, the utilities $u(A) = 10$, $u(B) = 20$ and $v(A) = 22$, $v(B) = 42$ are equivalent in the sense of von Neumann–Morgenstern, because $v = 2u + 2$, with $22 = 2 \cdot 10 + 2$ and $42 = 2 \cdot 20 + 2$.

A nonlinear transformation can change the order of two lotteries, and the St. Petersburg game is an example. For positive amounts of money, $u(x) = x$ and $v(x) = \ln x$ are equivalent under certainty, because the two functions are increasing, but $\ln x$ is not a positive affine transformation of $x$. With $u$, the game has an infinite expected utility, so it is better than every sure gain, which is the paradox. With $v$, its expected utility is finite.

$$
E[\ln X] = \sum_{n=1}^{\infty} \ln(2^n) \left(\frac{1}{2}\right)^n = \ln 2 \sum_{n=1}^{\infty} \frac{n}{2^n} = 2 \ln 2 = \ln 4
$$

This is the utility of a sure gain of $4$ euros, so every sure gain of more than $4$ euros is better than the game. This result agrees with the small amounts that real people pay.
