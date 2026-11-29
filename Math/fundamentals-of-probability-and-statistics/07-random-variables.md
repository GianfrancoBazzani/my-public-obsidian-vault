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

Thus $X$ is a **measurable function**, and each event "$X \in B$" has the probability $P(X^{-1}(B))$. For example, $F_X(x) = P(X \le x)$ uses $B = (-\infty, x]$.

So $X$ preserves the σ-algebra structures in the inverse direction, from the Borel σ-algebra of the arrival space $\mathbb{R}$ to the σ-algebra $\Sigma$ of the departure space $\Omega$.

A random variable does not have to be continuous. Every continuous function is measurable, but the converse is false, as the indicator function of $[0, 1]$ shows.

The usual transformations in probability keep measurability. If $g : \mathbb{R} \to \mathbb{R}$ is measurable, for example continuous, then $g(X)$ is a random variable, because $(g \circ X)^{-1}(B) = X^{-1}(g^{-1}(B))$. Examples are $aX + b$, $X^2$ and $e^X$.

## 7.3 Characterization of Measurability

**Proposition (characterization of measurability).** On a probability space $(\Omega, \Sigma, P)$, a function $X : (\Omega, \Sigma, P) \to (\mathbb{R}, \mathcal{B}(\mathbb{R}))$ is a random variable if and only if

$$
\lbrace X \le c \rbrace \in \Sigma \quad \forall c \in \mathbb{R}
$$

Here $\lbrace X \le c \rbrace = X^{-1}((-\infty, c])$. Thus it is enough to check the half-lines $(-\infty, c]$, not every Borel set, because they generate $\mathcal{B}(\mathbb{R})$ and the preimage keeps complements and countable unions.

The condition is equivalent to the same condition for $\lbrace X > c \rbrace$, $\lbrace X < c \rbrace$ or $\lbrace X \ge c \rbrace$, because $\Sigma$ is closed under complements and countable unions and intersections.

$$
\lbrace X > c \rbrace = \lbrace X \le c \rbrace^c, \quad \lbrace X < c \rbrace = \bigcup_{n=1}^{\infty} \left\lbrace X \le c - \frac{1}{n} \right\rbrace, \quad \lbrace X \ge c \rbrace = \lbrace X < c \rbrace^c
$$

The same steps give the converse, for example $\lbrace X \le c \rbrace = \bigcap_{n=1}^{\infty} \left\lbrace X < c + \frac{1}{n} \right\rbrace$.
