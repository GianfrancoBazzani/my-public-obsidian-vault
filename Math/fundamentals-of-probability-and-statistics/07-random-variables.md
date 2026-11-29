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

**Definition (random variable).** A **random variable** is a function $X : \Omega \to \mathbb{R}$ on a probability space $(\Omega, \Sigma, P)$ such that

$$
X^{-1}(B) \in \Sigma \quad \forall B \in \mathcal{B}(\mathbb{R})
$$

Here $\mathcal{B}(\mathbb{R})$ is the Borel σ-algebra, written $\beta(\mathbb{R})$ in [4 Measure Theory](04-measure-theory.md), and $X^{-1}(B)$ is the preimage of $B$.

$$
X^{-1}(B) = \lbrace \omega \in \Omega : X(\omega) \in B \rbrace
$$

In the multidimensional case, $X : \Omega \to \mathbb{R}^k$ and the condition applies to every $B \in \mathcal{B}(\mathbb{R}^k)$.

A function with this property is a **measurable function**. The condition makes sure that each event "$X \in B$" is in $\Sigma$, so it has a probability $P(X \in B) = P(X^{-1}(B))$. For example, $B = (-\infty, x]$ is a Borel set, so $F_X(x) = P(X \le x)$ is defined for every $x \in \mathbb{R}$.

Thus a random variable preserves the σ-algebra structures in the inverse direction, from the arrival space $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$, where the Borel σ-algebra is, to the departure space $(\Omega, \Sigma, P)$. The preimage keeps the set operations, because $X^{-1}(B^c) = (X^{-1}(B))^c$ and $X^{-1}(\bigcup_n B_n) = \bigcup_n X^{-1}(B_n)$. Thus the class $\lbrace X^{-1}(B) : B \in \mathcal{B}(\mathbb{R}) \rbrace$ is a σ-algebra contained in $\Sigma$.

A random variable does not have to be continuous. Every continuous function $\mathbb{R} \to \mathbb{R}$ is measurable, but many measurable functions are not continuous, such as the indicator function of $[0, 1]$. Also, $\Omega$ usually has no topology, so continuity on $\Omega$ has no meaning.

For the usual transformations in probability, measurability is almost always guaranteed. If $X$ is a random variable and $g : \mathbb{R} \to \mathbb{R}$ is a measurable function, such as a continuous function, then $g(X)$ is also a random variable, because $(g \circ X)^{-1}(B) = X^{-1}(g^{-1}(B))$ and $g^{-1}(B)$ is a Borel set. For example, $aX + b$, $X^2$ and $e^X$ are random variables.
