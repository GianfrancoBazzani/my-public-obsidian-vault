# 8 Multivariable Distributions

## 8.1 Bivariate Distributions

The most interesting statistical problems involve more than one measurement of each outcome of a random experiment, such as the height and the weight of a person or the two numbers of a roll of two dice. These problems need

- relations and comparisons between the measurements, for example whether taller people are also heavier,
- an extension of our mathematical structure from one random variable to several random variables on the same probability space $(\Omega, \Sigma, P)$,
- the distributions of pairs, triples and, in general, vectors of random variables.

A vector of random variables is a **random vector**, the multidimensional case of a random variable (see [7 Random Variables](07-random-variables.md)), with $\mathbf{X}^{-1}(B) \in \Sigma$ for every $B \in \mathcal{B}(\mathbb{R}^n)$.

$$
\mathbf{X} = (X_1, \dots, X_n) : \Omega \to \mathbb{R}^n, \quad \omega \mapsto (X_1(\omega), \dots, X_n(\omega))
$$

We start with the simplest case, $n = 2$, which gives the **bivariate distributions** of pairs $(X, Y)$ of random variables.

### 8.1.1 Bivariate Probability Function

**Definition (bivariate probability function).** If $X$ and $Y$ are discrete random variables on the same sample space $\Omega$, their **bivariate probability function**, also called the joint PMF, is

$$
p(x, y) = P(X = x, Y = y) = P(\lbrace \omega \in \Omega : X(\omega) = x \rbrace \cap \lbrace \omega \in \Omega : Y(\omega) = y \rbrace)
$$

It has two properties, the same as the PMF of one random variable.

- $p(x, y) \ge 0$ for all the points $(x, y)$.
- $\sum_x \sum_y p(x, y) = 1$, where the sums are over all the values of $X$ and $Y$.

For example, for a roll of two fair dice with the results $X$ and $Y$, $p(x, y) = \frac{1}{36}$ for $x, y \in \lbrace 1, \dots, 6 \rbrace$, and the 36 values add up to 1.

## 8.2 Marginal Distributions

From a bivariate probability function $p(x, y)$, we can get the univariate distributions of $X$ and $Y$ by addition.

$$
p_X(x) = \sum_{\text{all } y} p(x, y)
$$

$$
p_Y(y) = \sum_{\text{all } x} p(x, y)
$$

These are the **marginal probability functions** of $X$ and $Y$. Each one is the PMF of one random variable, so $p_X(x) \ge 0$ and $\sum_x p_X(x) = 1$.

The name comes from a table of $p(x, y)$ with one row for each $x$ and one column for each $y$. The sums of the rows and of the columns go in the margins of the table.

For example, for two fair dice, $p_X(x) = \sum_{y=1}^{6} \frac{1}{36} = \frac{1}{6}$ for each $x \in \lbrace 1, \dots, 6 \rbrace$, which is the PMF of one fair die.

### 8.2.1 Justification of the Marginals

The event $\lbrace X = x \rbrace$ is the union of the events where $X = x$ and $Y$ has each one of its values $y_1, y_2, \dots$, which are countably many because $Y$ is discrete.

$$
\lbrace X = x \rbrace = \lbrace X = x, Y = y_1 \rbrace \cup \lbrace X = x, Y = y_2 \rbrace \cup \dots = \bigcup_{\text{all } y} \lbrace X = x, Y = y \rbrace
$$

These events are mutually exclusive, because $Y$ cannot have two different values for the same outcome $\omega$. Thus the σ-additivity of $P$ (see [4 Measure Theory](04-measure-theory.md)) gives

$$
P(X = x) = \sum_{\text{all } y} P(X = x, Y = y) = \sum_{\text{all } y} p(x, y)
$$

This is the law of total probability with the partition $\lbrace Y = y \rbrace$ of $\Omega$ (see [5 Conditional Probability and Fundamental Theorems](05-conditional-probability-and-fundamental-theorems.md)). The same argument with the events $\lbrace X = x \rbrace$ gives $p_Y(y)$.

### 8.2.2 Marginals Do Not Determine the Bivariate Distribution

**Key fact.** We can always find the marginal distributions from the bivariate distribution, but in general we **cannot** reconstruct the bivariate distribution from the marginals only.

For example, toss a fair coin 3 times and let $X$ be the number of heads and $Y = 3 - X$ the number of tails. Then toss the coin 3 more times and let $Z$ be the number of heads in these new tosses. $X$, $Y$ and $Z$ all have the same distribution, Binomial $\left(3, \frac{1}{2}\right)$.

| $p(x, y)$ | $y = 0$ | $y = 1$ | $y = 2$ | $y = 3$ | $p_X(x)$ |
|---|---|---|---|---|---|
| $x = 0$ | 0 | 0 | 0 | 1/8 | 1/8 |
| $x = 1$ | 0 | 0 | 3/8 | 0 | 3/8 |
| $x = 2$ | 0 | 3/8 | 0 | 0 | 3/8 |
| $x = 3$ | 1/8 | 0 | 0 | 0 | 1/8 |
| $p_Y(y)$ | 1/8 | 3/8 | 3/8 | 1/8 | 1 |

| $p(x, z)$ | $z = 0$ | $z = 1$ | $z = 2$ | $z = 3$ | $p_X(x)$ |
|---|---|---|---|---|---|
| $x = 0$ | 1/64 | 3/64 | 3/64 | 1/64 | 1/8 |
| $x = 1$ | 3/64 | 9/64 | 9/64 | 3/64 | 3/8 |
| $x = 2$ | 3/64 | 9/64 | 9/64 | 3/64 | 3/8 |
| $x = 3$ | 1/64 | 3/64 | 3/64 | 1/64 | 1/8 |
| $p_Z(z)$ | 1/8 | 3/8 | 3/8 | 1/8 | 1 |

The two tables have exactly the same marginals, but the bivariate distributions $p(x, y)$ and $p(x, z)$ are completely different. In the first table, all the probability is on the line $x + y = 3$. In the second table, each point has the probability $p_X(x) p_Z(z)$, because the two groups of tosses do not affect each other.

Thus the marginals do not uniquely determine the joint distribution. We also need information about how the knowledge of one variable affects the other, which is **conditional information**. In the example, the value of $X$ gives the exact value of $Y$, but it gives no information about $Z$.

## 8.3 Conditional Probability Function

We formalize the conditional information with a **conditional probability function**.

$$
p(y \mid x) = P(Y = y \mid X = x)
$$

We read it as "the probability that $Y = y$, given that $X = x$". The definition of conditional probability (see [5 Conditional Probability and Fundamental Theorems](05-conditional-probability-and-fundamental-theorems.md)) gives

$$
p(y \mid x) = \frac{P(X = x, Y = y)}{P(X = x)} = \frac{p(x, y)}{p_X(x)}
$$

for each $x$ with $p_X(x) > 0$.

For a fixed $x$, $p(y \mid x)$ is a PMF in $y$, because its values are non-negative and add up to $\frac{p_X(x)}{p_X(x)} = 1$. In the example of the coin tosses, $p(y \mid x) = 1$ for $y = 3 - x$ and $p(y \mid x) = 0$ for the other values of $y$. But $p(z \mid x) = \frac{p_X(x) p_Z(z)}{p_X(x)} = p_Z(z)$, so the value of $X$ does not change the distribution of $Z$.

### 8.3.1 Independence of Random Variables

**Definition (independent random variables).** $X$ and $Y$ are **independent random variables** if

$$
p(y \mid x) = p_Y(y) \quad \text{for all the pairs } (x, y)
$$

The formula $p(y \mid x) = \frac{p(x, y)}{p_X(x)}$ gives an equivalent condition, which also applies to the values $x$ with $p_X(x) = 0$.

$$
p(x, y) = p_X(x) \cdot p_Y(y) \quad \text{for all } x, y
$$

Thus $X$ and $Y$ are independent only if **all** the pairs of events $\lbrace X = x \rbrace$ and $\lbrace Y = y \rbrace$ are independent, with the product rule for independent events (see [5 Conditional Probability and Fundamental Theorems](05-conditional-probability-and-fundamental-theorems.md)). If the condition fails for even one pair $(x_0, y_0)$, then $X$ and $Y$ are dependent.

### 8.3.2 Construction of Bivariate Distributions

The formula $p(y \mid x) = \frac{p(x, y)}{p_X(x)}$ also gives the bivariate probability function as a product.

$$
p(x, y) = p_X(x) \cdot p(y \mid x) \quad \text{for all } x, y
$$

If $p_X(x) = 0$, then $p(x, y) = 0$ and the product is also 0 for any value of $p(y \mid x)$.

**Key conclusion.** We can construct a bivariate distribution from two components.

- A marginal distribution, such as $p_X(x)$.
- The conditional distribution of the other variable given the first, such as $p(y \mid x)$.

Thus the marginal distributions alone are not sufficient to construct a bivariate distribution (see 8.2.2), but the conditional probability function gives exactly the additional information that we need.

## 8.4 Continuous Bivariate Distributions

The distribution of a pair of continuous random variables $X$ and $Y$ has a **bivariate probability density function** $f(x, y)$, also called the joint PDF.

**Geometric interpretation.** If we think of the pair $(X, Y)$ as a random point in the plane, then $f(x, y)$ is a surface in 3-dimensional space. The probability that $(X, Y)$ falls in a region $A$ of the plane is the volume under the surface $f(x, y)$ over that region.

$$
P((X, Y) \in A) = \iint_A f(x, y) dx dy
$$

For the rectangular region $a < X < b$ and $c < Y < d$, this volume is a double integral with constant limits.

$$
P(a < X < b, c < Y < d) = \int_c^d \int_a^b f(x, y) dx dy
$$

### 8.4.1 Properties of the Bivariate Density

Every bivariate density function has two properties, the same as the PDF of one random variable.

- $f(x, y) \ge 0$ for all $x, y$.
- $\int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(x, y) dx dy = 1$.

**Intuitive interpretation.** A continuous bivariate distribution is a unit mass that is spread over the plane. In the discrete case, the mass is concentrated in separate points.

### 8.4.2 Marginal Densities

From a bivariate density $f(x, y)$, we can calculate the **marginal densities** of $X$ and $Y$.

$$
f_X(x) = \int_{-\infty}^{\infty} f(x, y) dy \quad \text{for all } x
$$

$$
f_Y(y) = \int_{-\infty}^{\infty} f(x, y) dx \quad \text{for all } y
$$

**Analogy with the discrete case.** The integrals replace the sums of the marginal probability functions (see 8.2), but the concept is the same. We integrate over all the possible values of the other variable.

**Important conclusion.** As in the discrete case (see 8.2.2), we cannot construct a bivariate density from the marginal densities only. We cannot reconstruct all of the surface $f(x, y)$ from its two side views $f_X(x)$ and $f_Y(y)$. We need more information, which is the **conditional densities**.

## 8.5 Conditional Densities

**Definition (conditional probability density).** As in the discrete case (see 8.3), the **conditional probability density** of a continuous random variable $Y$ given a continuous random variable $X$ is

$$
f(y \mid x) = \frac{f(x, y)}{f_X(x)} \quad \text{if } f_X(x) > 0
$$

and $f(y \mid x)$ is undefined if $f_X(x) = 0$.

This definition is a significant extension of the discrete case. For a continuous random variable $X$, $P(X = x) = 0$ for each $x$ (see [6 Distribution Functions](06-distribution-functions.md)), and we have not yet defined conditional probabilities given an event of probability zero. Thus the formula is a definition by analogy, not a consequence of the definition of conditional probability.

### 8.5.1 Justification of the Conditional Density

The best way to justify the definition of $f(y \mid x)$ is to start with how we will use it. $f(y \mid x)$ is a density, so it gives conditional probabilities as areas, by integration.

$$
P(a < Y \le b \mid X = x) = \int_a^b f(y \mid x) dy \quad \text{for all } a < b
$$

We proceed heuristically. By $P(a < Y \le b \mid X = x)$, we surely mean something very close to $P(a < Y \le b \mid x \le X \le x + h)$ for a very small $h$. If $f_X(x) > 0$, this last probability is well defined, because $P(x \le X \le x + h) > 0$, even if it is very small. The definition of conditional probability, and then the integrals of $f(x, y)$ over a rectangle (see 8.4) and of $f_X$ over an interval, give

$$
\begin{aligned}
P(a < Y \le b \mid X = x) &\approx P(a < Y \le b \mid x \le X \le x + h) \\
&= \frac{P(x \le X \le x + h, a < Y \le b)}{P(x \le X \le x + h)} \\
&= \frac{\int_a^b \left[ \int_x^{x+h} f(u, y) du \right] dy}{\int_x^{x+h} f_X(u) du}
\end{aligned}
$$

If the value of $f_X(u)$ does not change much for $u$ in the small interval $[x, x + h]$, then the denominator is approximately the area of a rectangle with base $h$ and height $f_X(x)$.

$$
\int_x^{x+h} f_X(u) du \approx f_X(x) \cdot h
$$

In the same way, if for a fixed $y$ the value of $f(u, y)$ does not change much for $u$ in the small interval $[x, x + h]$, then the inner integral of the numerator is approximately the same type of rectangle.

$$
\int_x^{x+h} f(u, y) du \approx f(x, y) \cdot h
$$

We substitute these approximations in the ratio of integrals, and $h$ cancels.

$$
\begin{aligned}
P(a < Y \le b \mid X = x) &\approx \frac{\int_a^b f(x, y) \cdot h dy}{f_X(x) \cdot h} \\
&= \frac{\int_a^b f(x, y) dy}{f_X(x)} \\
&= \int_a^b \left[ \frac{f(x, y)}{f_X(x)} \right] dy
\end{aligned}
$$

We compare this result with $P(a < Y \le b \mid X = x) = \int_a^b f(y \mid x) dy$, the use of a density function at the start of this subsection. The integrands agree, so we get the formula of the conditional density $f(y \mid x) = \frac{f(x, y)}{f_X(x)}$ (see 8.5).

This argument is not a mathematically rigorous proof that this formula is the appropriate definition of the conditional density, but it captures the essence of a possible rigorous approach.


## 8.6 Independence Conditions

**Definition (independent continuous random variables).** If

$$
f(y \mid x) = f_Y(y) \quad \text{for all } y \text{ and all } x \text{ with } f_X(x) > 0
$$

or, equivalently,

$$
f(x \mid y) = f_X(x) \quad \text{for all } x \text{ and all } y \text{ with } f_Y(y) > 0
$$

or, equivalently,

$$
f(x, y) = f_X(x) \cdot f_Y(y) \quad \text{for all } x \text{ and } y
$$

then $X$ and $Y$ are **independent random variables**.

The three conditions are equivalent because $f(y \mid x) = \frac{f(x, y)}{f_X(x)}$ and $f(x \mid y) = \frac{f(x, y)}{f_Y(y)}$. This is the same definition as in the discrete case (see 8.3.1), with densities in place of probability functions.

**Equivalence with the independence of events.** Each one of these conditions is equivalent to

$$
P(a < X < b, c < Y < d) = P(a < X < b) \cdot P(c < Y < d) \quad \text{for all } a, b, c, d
$$

Thus $X$ and $Y$ are independent if and only if all the pairs of events $\lbrace a < X < b \rbrace$ and $\lbrace c < Y < d \rbrace$ are independent (see [5 Conditional Probability and Fundamental Theorems](05-conditional-probability-and-fundamental-theorems.md)). For example, if $f(x, y) = f_X(x) \cdot f_Y(y)$, then the double integral over the rectangle is the product of two integrals, $\int_c^d \int_a^b f_X(x) f_Y(y) dx dy = \int_a^b f_X(x) dx \cdot \int_c^d f_Y(y) dy$.

If any one of these conditions fails, then $X$ and $Y$ are **dependent**. The conditions are equivalent, so if one fails, all of them fail.

### 8.6.1 Construction of Bivariate Densities

In general, a marginal density, such as $f_X(x)$, and a set of conditional densities, such as the densities $f(y \mid x)$ of $Y$ given $X$, determine the bivariate density. The definition of the conditional density (see 8.5) gives

$$
f(x, y) = f_X(x) f(y \mid x) \quad \text{for all } x, y
$$

**Conclusion.** As in the discrete case (see 8.3.2), the marginal densities alone are not sufficient to construct a bivariate density, but the conditional densities give exactly the additional information that we need.

## 8.7 Expected Values of Transformations of Bivariate Random Variables

As in the univariate case, a transformation of a bivariate random variable $(X, Y)$ is another random variable, defined as a function $h(X, Y)$ of the pair (see [7 Random Variables](07-random-variables.md)). For example, these are all transformations of the pair $(X, Y)$.

- $h_1(X, Y) = X + Y$
- $h_2(X, Y) = X - Y$
- $h_3(X, Y) = X \cdot Y$

One way to find $E[h(X, Y)]$ is to find the distribution of $h(X, Y)$ first. But we can find $E[h(X, Y)]$ without this intermediate step. A generalized change of variables argument gives these formulas.

**Discrete case.**

$$
E[h(X, Y)] = \sum_x \sum_y h(x, y) p(x, y)
$$

**Continuous case.**

$$
E[h(X, Y)] = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} h(x, y) f(x, y) dx dy
$$

These formulas are true when the sums and integrals do not diverge. The function $h$ does not have to be monotone or continuous.

**Expected value from the marginals.** With $h(x, y) = x$, the formulas give $E[X]$ from the marginal $p_X$ (see 8.2) or the marginal density $f_X$ (see 8.4.2).

$$
E[X] = \sum_x \sum_y x p(x, y) = \sum_x x \sum_y p(x, y) = \sum_x x p_X(x)
$$

$$
E[X] = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} x f(x, y) dy dx = \int_{-\infty}^{\infty} x \int_{-\infty}^{\infty} f(x, y) dy dx = \int_{-\infty}^{\infty} x f_X(x) dx
$$

Both results are the definition of $E[X]$ for one random variable (see [9 Expected Value](09-expected-value.md)), so the bivariate formulas agree with it. The change of the order of the sums or integrals is correct when $E[|X|] < \infty$. The same argument with $h(x, y) = y$ gives $E[Y]$ from $p_Y$ or $f_Y$. Thus the marginals are sufficient for $E[X]$ and $E[Y]$, but $E[XY]$ needs the bivariate distribution, which the marginals do not determine (see 8.2.2), except when $X$ and $Y$ are independent.

**Relation with independence.** For example, let $X$ be uniform on $(0, 1)$, and given $X = x$, let $Y$ be uniform on $(0, x)$. Then $f_X(x) = 1$ and $f(y \mid x) = \frac{1}{x}$, so $f(x, y) = \frac{1}{x}$ for $0 < y < x < 1$ (see 8.6.1). The continuous formula gives

$$
\begin{aligned}
E[X] &= \frac{1}{2} \\
E[Y] &= \int_0^1 \int_0^x y \cdot \frac{1}{x} dy dx = \int_0^1 \frac{x}{2} dx = \frac{1}{4} \\
E[XY] &= \int_0^1 \int_0^x xy \cdot \frac{1}{x} dy dx = \int_0^1 \frac{x^2}{2} dx = \frac{1}{6}
\end{aligned}
$$

$E[X] = \frac{1}{2}$ comes from the marginal $f_X(x) = 1$. The marginal $f_Y(y) = \int_y^1 \frac{1}{x} dx = -\ln y$ for $0 < y < 1$ gives the same $E[Y] = \int_0^1 -y \ln y dy = \frac{1}{4}$ as the double integral.

We note that $E[X] E[Y] = \frac{1}{2} \cdot \frac{1}{4} = \frac{1}{8}$, so $E[XY] \ne E[X] E[Y]$. We will see later that this reflects the fact that $X$ and $Y$ are not independent. Here $f(y \mid x) = \frac{1}{x}$ changes with $x$, so it is not equal to $f_Y(y)$ (see 8.6).

## 8.8 Higher Dimensions

We concentrated on bivariate distributions because they are mathematically simple, and because they are easier to visualize than distributions of higher dimensions. But the same ideas extend to higher dimensions.

**Discrete trivariate distributions.** If $X_1, X_2, X_3$ are three discrete random variables, a probability function describes their trivariate distribution.

$$
p(x_1, x_2, x_3) = P(X_1 = x_1, X_2 = x_2, X_3 = x_3)
$$

with the normalization property

$$
\sum_{\text{all } x_1, x_2, x_3} p(x_1, x_2, x_3) = 1
$$

**Continuous multivariate distributions.** If $X_1, X_2, X_3$ are continuous, a density $f(x_1, x_2, x_3)$ describes their distribution, with

$$
\int_{-\infty}^{\infty} \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(x_1, x_2, x_3) dx_1 dx_2 dx_3 = 1
$$

The same integral over a restricted region $A$ of the space of $X_1, X_2, X_3$ gives the probability that the random point $(X_1, X_2, X_3)$ falls in that region.

$$
P((X_1, X_2, X_3) \in A) = \iiint_A f(x_1, x_2, x_3) dx_1 dx_2 dx_3
$$

**Independence in higher dimensions.** A collection of random variables $X_1, X_2, \dots, X_n$ is **independent** if their multivariate distribution factors into a product of the univariate distributions, for all the values of the arguments. In the discrete case,

$$
p(x_1, x_2, \dots, x_n) = p_{X_1}(x_1) p_{X_2}(x_2) \cdots p_{X_n}(x_n)
$$

and in the continuous case,

$$
f(x_1, x_2, \dots, x_n) = f_{X_1}(x_1) f_{X_2}(x_2) \cdots f_{X_n}(x_n)
$$

The terms on the right side are the **marginal distributions** of the $X_i$. For $n = 2$, this is the condition of independence of 8.3.1 and 8.6.
