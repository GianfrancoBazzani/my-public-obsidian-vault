# 7 Random Variables

## 7.1 Introduction

The concept of a distribution function is almost the same as the concept of a random variable.

Random variables are the central concept of all of probability theory. A random variable $X$ maps each possible outcome $\omega \in \Omega$ to a numerical result, and these results are usually the object of our study.

$$
X : \Omega \to \mathbb{R}, \quad \omega \mapsto X(\omega)
$$

For example, for one toss of a coin, $X(\text{heads}) = 1$ and $X(\text{tails}) = 0$.

Thus a random variable gives a "numerical label" to each result of a random experiment. Its associated distribution function

$$
F_X(x) = P(X \le x) = P(\lbrace \omega \in \Omega : X(\omega) \le x \rbrace)
$$

is a distribution function on $\mathbb{R}$ (see [6 Distribution Functions](06-distribution-functions.md)). With it, we can work on $\mathbb{R}$, or on $\mathbb{R}^n$ for a vector of $n$ random variables, and use the tools of mathematical analysis to calculate probabilities.

## 7.2 Definition of Random Variable

**Definition (random variable).** A **random variable** on a probability space $(\Omega, \Sigma, P)$ is a function $X : \Omega \to \mathbb{R}$, or $X : \Omega \to \mathbb{R}^k$ in the multidimensional case, such that

$$
X^{-1}(B) \in \Sigma \quad \forall B \in \mathcal{B}(\mathbb{R})
$$

Here $\mathcal{B}(\mathbb{R})$ is the Borel σ-algebra, $\mathcal{B}(\mathbb{R}^k)$ in the multidimensional case, and $X^{-1}(B)$ is the preimage of $B$.

$$
X^{-1}(B) = \lbrace \omega \in \Omega : X(\omega) \in B \rbrace
$$

Thus $X$ is a **measurable function**. It preserves the σ-algebra structures in the inverse direction, from the Borel σ-algebra of the arrival space $\mathbb{R}$ to the σ-algebra $\Sigma$ of the departure space $\Omega$.

So each event $\lbrace X \in B \rbrace$ has the probability $P(X^{-1}(B))$. For example, $F_X(x) = P(X \le x)$ uses $B = (-\infty, x]$.

A random variable does not have to be continuous. Every continuous function is measurable, but the converse is false, as the indicator function of $[0, 1]$ shows.

## 7.3 Characterization of Measurability

**Proposition (characterization of measurability).** A function $X : (\Omega, \Sigma, P) \to (\mathbb{R}, \mathcal{B}(\mathbb{R}))$ is a random variable if and only if

$$
\lbrace X \le c \rbrace \in \Sigma \quad \forall c \in \mathbb{R}
$$

Here $\lbrace X \le c \rbrace = X^{-1}((-\infty, c])$. Thus it is enough to check the half-lines $(-\infty, c]$, not every Borel set, because they generate $\mathcal{B}(\mathbb{R})$ and the preimage keeps complements and countable unions.

The condition is equivalent to the same condition for $\lbrace X > c \rbrace$, $\lbrace X < c \rbrace$ or $\lbrace X \ge c \rbrace$, because $\Sigma$ is closed under complements and countable unions and intersections.

$$
\lbrace X > c \rbrace = \lbrace X \le c \rbrace^c, \quad \lbrace X < c \rbrace = \bigcup_{n=1}^{\infty} \left\lbrace X \le c - \frac{1}{n} \right\rbrace, \quad \lbrace X \ge c \rbrace = \lbrace X < c \rbrace^c
$$

The same steps give the converse, for example $\lbrace X \le c \rbrace = \bigcap_{n=1}^{\infty} \left\lbrace X < c + \frac{1}{n} \right\rbrace$.

## 7.4 Measurable Transformations of Random Variables

**Proposition (measurable transformation of random variables).** If $X : (\Omega, \Sigma, P) \to (\mathbb{R}, \mathcal{B}(\mathbb{R}))$ is a random variable and $g : \mathbb{R} \to \mathbb{R}$ is measurable with respect to $\mathcal{B}(\mathbb{R})$, that is,

$$
g^{-1}(B) \in \mathcal{B}(\mathbb{R}) \quad \forall B \in \mathcal{B}(\mathbb{R})
$$

then $g(X)$ is also a random variable. The reason is that $g^{-1}(B)$ is a Borel set, so $(g \circ X)^{-1}(B) = X^{-1}(g^{-1}(B)) \in \Sigma$.

This is true in particular for every continuous $g$, because the preimage of an open set under $g$ is open, and the open sets generate $\mathcal{B}(\mathbb{R})$.

**Consequence.** If $X$ is a random variable, then $X + c$, $cX$, $|X|^c$, $X^n$, $\log X$ and $e^X$ are also random variables, for all $c \in \mathbb{R}$ and $n \in \mathbb{N}$. Each one is $g(X)$ for a continuous $g$, where $g$ is defined, so $\log X$ needs $X > 0$ and $|X|^c$ with $c < 0$ needs $X \neq 0$.

**Proposition (multidimensional transformation of random variables).** Let $X_1, X_2, \dots, X_k$ be random variables on the same probability space $(\Omega, \Sigma, P)$ and let $g : \mathbb{R}^k \to \mathbb{R}$ be a measurable function, that is,

$$
g^{-1}(B) \in \mathcal{B}(\mathbb{R}^k) \quad \forall B \in \mathcal{B}(\mathbb{R})
$$

Then $g(X_1, X_2, \dots, X_k)$ is also a random variable. Thus this is also true for every continuous $g$.

The reason is that the vector $(X_1, X_2, \dots, X_k) : \Omega \to \mathbb{R}^k$ is measurable, because the sets $(-\infty, c_1] \times \dots \times (-\infty, c_k]$ generate $\mathcal{B}(\mathbb{R}^k)$ and their preimages $\bigcap_{i=1}^{k} \lbrace X_i \le c_i \rbrace$ are in $\Sigma$. Then the composition with $g$ is measurable, as in the one-dimensional case.

**Consequence.** If $X_1, X_2, \dots, X_k$ are random variables, then the following functions are also random variables, because each one is $g(X_1, X_2, \dots, X_k)$ for a continuous $g$.

$$
\sum_{i=1}^{k} X_i, \quad \prod_{i=1}^{k} X_i, \quad \max_{i=1, \dots, k} X_i, \quad \min_{i=1, \dots, k} X_i, \quad \prod_{i=1}^{k-1} (X_{i+1} - X_i)^2
$$

## 7.5 Measurability and Limits

**Proposition (measurability is preserved under limits).** If $\lbrace X_n \rbrace_{n \in \mathbb{N}}$ is a sequence of random variables on the same probability space $(\Omega, \Sigma, P)$, then the following functions are also random variables.

$$
\sup_n X_n, \quad \inf_n X_n, \quad \limsup_{n \to \infty} X_n, \quad \liminf_{n \to \infty} X_n, \quad \lim_{n \to \infty} X_n
$$

This is true if these functions are finite at every $\omega \in \Omega$, and, for $\lim X_n$, if the limit exists. A finite $X_n(\omega)$ for each $n$ is not sufficient, because $X_n = n$ gives $\sup_n X_n = \infty$.

The reason uses the characterization of measurability. For every $c \in \mathbb{R}$,

$$
\left\lbrace \sup_n X_n \le c \right\rbrace = \bigcap_{n} \lbrace X_n \le c \rbrace \in \Sigma, \qquad \left\lbrace \inf_n X_n < c \right\rbrace = \bigcup_{n} \lbrace X_n < c \rbrace \in \Sigma
$$

Then $\limsup X_n = \inf_n \sup_{m \ge n} X_m$ and $\liminf X_n = \sup_n \inf_{m \ge n} X_m$ (see [2 Sequences of Sets](02-sequences-of-sets.md)). If the limit exists, it is equal to $\limsup X_n$.

This property is important for **stochastic processes**, which are sequences of random variables with a dependence structure between them.

## 7.6 Induced Probability Measure

The real advantage of a random variable $X$ is its associated **induced probability measure** $P_X$, also called the **distribution** of $X$. The measure $P$ acts on $(\Omega, \Sigma)$, but $P_X$ acts on $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$.

$$
P_X(B) = P(X \in B) = P(\lbrace \omega \in \Omega : X(\omega) \in B \rbrace) \quad \forall B \in \mathcal{B}(\mathbb{R})
$$

For example, if $X$ is the result of a fair die, then $P_X([0, 2.5]) = P(\lbrace 1, 2 \rbrace) = \frac{1}{3}$.

$P_X$ is a probability measure, because the preimage keeps disjoint unions and $P_X(\mathbb{R}) = P(\Omega) = 1$. The arrival space $(\mathbb{R}, \mathcal{B}(\mathbb{R}), P_X)$ is the **probability space induced by $X$**.

As a probability measure, $P_X$ has an associated distribution function $F_X$.

$$
F_X(x) = P_X((-\infty, x]) = P(\lbrace \omega \in \Omega : X(\omega) \le x \rbrace) = P(X \le x)
$$

$F_X$ gives $P_X$ back (see [6 Distribution Functions](06-distribution-functions.md)), so a random variable and its distribution function give the same probabilities on $\mathbb{R}$.

The terms of this chain are different objects with the same value.

- **$F_X$** is the cumulative distribution function (CDF) of $X$, a point function $\mathbb{R} \to [0, 1]$.
- **$P_X$** is the induced probability measure, a set function $\mathcal{B}(\mathbb{R}) \to [0, 1]$. Here it measures the half-line $(-\infty, x] \subseteq \mathbb{R}$.
- **$P$** is the original probability measure, a set function $\Sigma \to [0, 1]$. Here it measures the event $\lbrace X \le x \rbrace \subseteq \Omega$.

## 7.7 Random Variable Associated with a Distribution Function

Every random variable $X$ has a distribution function $F_X$. Conversely, every distribution function $F$ is the distribution function of a random variable.

**Proposition.** On the measure space $((0, 1), \mathcal{B}(0, 1), \lambda)$, where $\lambda$ is the Lebesgue measure, the function $F^\ast$ defined by

$$
F^\ast(y) = \min \lbrace x \in \mathbb{R} : F(x) \ge y \rbrace
$$

is the random variable associated with the distribution function $F$.

- **Probability space.** $\lambda((0, 1)) = 1$, so the space is a probability space with $\Omega = (0, 1)$ and $P = \lambda$.
- **The minimum exists.** For each $y \in (0, 1)$, the set $\lbrace x : F(x) \ge y \rbrace$ is a half-line $[x_0, \infty)$, because $F$ is non-decreasing, right-continuous and has the limits $0$ and $1$. Its minimum is $x_0$.
- **The distribution is $F$.** $F^\ast(y) \le x$ if and only if $y \le F(x)$. Thus $\lbrace F^\ast \le x \rbrace = (0, F(x)] \cap (0, 1)$ is a Borel set for every $x$, so $F^\ast$ is a random variable, and $P(F^\ast \le x) = \lambda((0, F(x)]) = F(x)$.

$F^\ast$ is the **quantile function**, or generalized inverse, of $F$. If $F$ is continuous and strictly increasing, then $F^\ast = F^{-1}$.

For example, the Bernoulli $(p)$ distribution has $F(x) = 1 - p$ for $0 \le x < 1$ and $F(x) = 1$ for $x \ge 1$. $F$ has no inverse, but $F^\ast(y) = 0$ for $y \le 1 - p$ and $F^\ast(y) = 1$ for $y > 1 - p$. Thus $P(F^\ast = 1) = \lambda((1 - p, 1)) = p$.

## 7.8 Distribution of a Transformation

A measurable transformation $Y = g(X)$ is a random variable. The next question is the distribution of $Y$ when $F_X$ is known. For example, the lognormal distribution is the distribution of $e^Z$ for a normal $Z$ (see [6 Distribution Functions](06-distribution-functions.md)).

### 7.8.1 General Method

The method moves the problem to the axis of $X$.

$$
F_Y(y) = P(g(X) \le y) = P(X \in g^{-1}((-\infty, y]))
$$

Thus we calculate the preimage $g^{-1}((-\infty, y])$, which can be a union of intervals, and we measure it with the known $F_X$. The method does not need $g$ to be injective. The first step is to draw $g$ and to study each part where it is monotone.

The preimage is different from the inverse function. For $g(x) = x^2$, the image of $[0, 2]$ is $[0, 4]$, and the preimage of $[0, 4]$ is $[-2, 2]$. The preimage always exists, but the inverse function exists only where $g$ is injective, such as $\arccos$ as the inverse of $\cos$ on $[0, \pi]$.

### 7.8.2 Linear Transformation

Let $Y = aX + b$ with $a \neq 0$.

- **If $a > 0$**, then $F_Y(y) = P\left(X \le \frac{y-b}{a}\right) = F_X\left(\frac{y-b}{a}\right)$.
- **If $a < 0$**, the inequality changes direction, so $F_Y(y) = P\left(X \ge \frac{y-b}{a}\right) = 1 - F_X\left(\left(\frac{y-b}{a}\right)^-\right)$.

The left limit $F_X(x^-)$ comes from the probabilities of intervals (see [6 Distribution Functions](06-distribution-functions.md)). It is different from $F_X(x)$ only if $F_X$ has a jump at $x$, so it is important only for a discrete or a mixed $X$.

### 7.8.3 Example with Two Intervals

Let $F_X(x) = \frac{x^2}{4}$ on $[0, 2]$, with $F_X = 0$ before $0$ and $F_X = 1$ after $2$, and let $Y = X^4 - 2X^2$. The function $g$ is even, with the minimum $g(\pm 1) = -1$, $g(0) = 0$ and $g(2) = 8$. The roots of $g(x) = y$ have $x^2 = 1 \pm \sqrt{1+y}$, so let $x_1 = \sqrt{1 - \sqrt{1+y}}$ and $x_2 = \sqrt{1 + \sqrt{1+y}}$. $F_X$ is continuous, so the left limits are not necessary.

- **If $y < -1$**, the preimage is empty, so $F_Y(y) = 0$.
- **If $-1 \le y < 0$**, the preimage is $[-x_2, -x_1] \cup [x_1, x_2]$. $F_X$ is $0$ on the negative interval, so $F_Y(y) = F_X(x_2) - F_X(x_1)$.
- **If $0 \le y < 8$**, the preimage is the single interval $[-x_2, x_2]$, so $F_Y(y) = F_X(x_2)$.
- **If $y \ge 8$**, then $F_Y(y) = 1$.

$$
F_Y(y) = \begin{cases} 0 & y < -1 \\ \frac{\sqrt{1+y}}{2} & -1 \le y < 0 \\ \frac{1 + \sqrt{1+y}}{4} & 0 \le y < 8 \\ 1 & y \ge 8 \end{cases}
$$

### 7.8.4 Example with Infinitely Many Intervals

Let $X$ be exponential $(1)$, with $F_X(x) = 1 - e^{-x}$ for $x \ge 0$, and let $Y = \cos X$. For $y \in [-1, 1)$, let $\alpha = \arccos y \in (0, \pi]$. The cosine is periodic, so the preimage of $(-\infty, y]$ is the union of the intervals $[2k\pi + \alpha, 2(k+1)\pi - \alpha]$ for $k \in \mathbb{Z}$. Only the intervals with $k \ge 0$ count, because $X \ge 0$. The sum is a geometric series.

$$
F_Y(y) = \sum_{k=0}^{\infty} \left( e^{-(2k\pi + \alpha)} - e^{-(2(k+1)\pi - \alpha)} \right) = \frac{e^{-\alpha} - e^{-(2\pi - \alpha)}}{1 - e^{-2\pi}}
$$

Also, $F_Y(y) = 0$ for $y < -1$ and $F_Y(y) = 1$ for $y \ge 1$.

### 7.8.5 Monotone Transformation

**Theorem.** If $X$ has the PDF $f_X$ and $g$ is strictly monotone and differentiable, then $Y = g(X)$ has the PDF

$$
f_Y(y) = f_X(g^{-1}(y)) \left\lvert \frac{d}{dy} g^{-1}(y) \right\rvert
$$

for $y$ in the image of $g$, and $f_Y(y) = 0$ for the other values of $y$.

If $g$ is increasing, then $F_Y(y) = F_X(g^{-1}(y))$, and the chain rule gives the formula. If $g$ is decreasing, then $F_Y(y) = 1 - F_X(g^{-1}(y))$, and the derivative has a minus sign. In this case $\frac{d}{dy} g^{-1}(y) < 0$, so the absolute value covers the two cases.

The general method works for every $g$, but this theorem needs a monotone $g$. For example, let $X$ be uniform on $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ and $Y = \tan X$. Then $g^{-1}(y) = \arctan y$ and $\frac{d}{dy} \arctan y = \frac{1}{1+y^2}$, so $f_Y(y) = \frac{1}{\pi (1+y^2)}$, which is the Cauchy $(0, 1)$ distribution.
