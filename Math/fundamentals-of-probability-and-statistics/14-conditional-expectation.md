# 14 Conditional Expectation

When two random variables (or random vectors) $X$ and $Y$ are related, observing $X = x$ updates the distribution of $Y$ and therefore updates its expected value. **Conditional expectation** formalizes that updated average.

## 14.1 Conditional Expectation (Continuous and Discrete)

Let $X \in \mathbb{R}^n$ and $Y \in \mathbb{R}^m$ be continuous random vectors with joint density $f_{(X, Y)}(x, y)$, marginal density $f_X(x)$, and conditional density $f_{Y \mid X}(y \mid x) = \frac{f_{(X, Y)}(x, y)}{f_X(x)}$ for $f_X(x) \gt 0$ (see [8 Multivariable Distributions](08-multivariable-distributions.md)).

**Definition (conditional expectation).** For an integrable function $g : \mathbb{R}^m \to \mathbb{R}$ and any $x$ with $f_X(x) \gt 0$, the **conditional expectation** of $g(Y)$ given $X = x$ is

$$
E[g(Y) \mid X = x] := \int_{\mathbb{R}^m} g(y) f_{Y \mid X}(y \mid x) dy
$$

For discrete random variables with conditional PMF $p_{Y \mid X}(y \mid x) = P(Y = y \mid X = x)$ and $p_X(x) \gt 0$, the integral becomes a sum.

$$
E[g(Y) \mid X = x] := \sum_y g(y) p_{Y \mid X}(y \mid x)
$$

This is the ordinary expectation of $g(Y)$ (see [9 Expected Value](09-expected-value.md)), computed with the conditional density $f_{Y \mid X}(y \mid x)$ in place of the marginal density $f_Y(y)$. For $g(y) = y$, it gives the conditional mean $E[Y \mid X = x] = \int_{\mathbb{R}^m} y f_{Y \mid X}(y \mid x) dy$.

For each fixed $x$, $E[g(Y) \mid X = x]$ is a number that depends on $x$. Replacing the fixed value $x$ by the random variable $X$ produces the random variable $E[g(Y) \mid X]$.

**Example (conditional probability).** If $g = \mathbf{1}_A$ for a measurable set $A \subseteq \mathbb{R}^m$, then

$$
E[\mathbf{1}_A(Y) \mid X = x] = \int_{\mathbb{R}^m} \mathbf{1}_A(y) f_{Y \mid X}(y \mid x) dy = \int_A f_{Y \mid X}(y \mid x) dy =: P(Y \in A \mid X = x)
$$

In other words, the conditional expectation of an indicator function is the **conditional probability** of the corresponding event.

> [!NOTE]
> **Key idea**
>
> Conditional expectation $E[g(Y) \mid X = x]$ averages $g(Y)$ using the conditional density $f_{Y \mid X}(y \mid x)$. When $g = \mathbf{1}_A$, it recovers the conditional probability $P(Y \in A \mid X = x)$.

## 14.2 Basic Properties

Conditional expectation inherits the core properties of ordinary expectation, plus a redundancy rule for transformations of the conditioning variable:

- **Linearity.** $E[a Y_1 + b Y_2 \mid X] = a E[Y_1 \mid X] + b E[Y_2 \mid X]$ for all $a, b \in \mathbb{R}$.
- **Positivity and monotonicity.** If $Y \ge 0$, then $E[Y \mid X] \ge 0$; if $Y_1 \le Y_2$, then $E[Y_1 \mid X] \le E[Y_2 \mid X]$.
- **Constants.** $E[c \mid X] = c$ for any constant $c \in \mathbb{R}$.
- **Redundant conditioning.** For any deterministic function $h$, $E[g(Y) \mid X, h(X)] = E[g(Y) \mid X]$, because once $X$ is known, $h(X)$ adds no new information.

## 14.3 Independence and Conditional Density

**Theorem (characterization of independence).** Continuous random vectors $X$ and $Y$ are independent ($X \perp Y$) if and only if

$$
f_{Y \mid X}(y \mid x) = f_Y(y) \qquad \text{for almost every } x \text{ with } f_X(x) > 0
$$

This follows directly from the factorization $f_{(X, Y)}(x, y) = f_X(x) f_Y(y)$ (see [8 Multivariable Distributions](08-multivariable-distributions.md)): dividing by $f_X(x)$ gives $f_{Y \mid X}(y \mid x) = f_Y(y)$, and multiplying back recovers $f_{(X, Y)}(x, y) = f_X(x) f_Y(y)$.

**Corollary.** Under independence, knowing $X$ adds no information about $Y$, so

$$
E[g(Y) \mid X] = E[g(Y)]
$$

Indeed, for almost every $x$ with $f_X(x) \gt 0$, substituting $f_{Y \mid X}(y \mid x) = f_Y(y)$ into the definition gives

$$
E[g(Y) \mid X = x] = \int_{\mathbb{R}^m} g(y) f_{Y \mid X}(y \mid x) dy = \int_{\mathbb{R}^m} g(y) f_Y(y) dy = E[g(Y)]
$$

Because this result does not depend on $x$, the random variable $E[g(Y) \mid X]$ reduces to the constant $E[g(Y)]$.

## 14.4 Pull-Out Property

**Theorem (pull-out property).** Let $h$ be a deterministic function depending only on $X$, and let $g$ be an integrable function (with $h(X)g(Y)$ also integrable). Then

$$
E[h(X) g(Y) \mid X = x] = h(x) E[g(Y) \mid X = x]
$$

Therefore, as an equality of random variables,

$$
E[h(X) g(Y) \mid X] = h(X) E[g(Y) \mid X]
$$

**Proof.** For a fixed $x$, $h(X) = h(x)$ is a constant with respect to the integration variable $y$, so it pulls straight out of the integral:

$$
\begin{aligned}
E[h(X) g(Y) \mid X = x] &= \int_{\mathbb{R}^m} h(x) g(y) f_{Y \mid X}(y \mid x) dy \\
&= h(x) \int_{\mathbb{R}^m} g(y) f_{Y \mid X}(y \mid x) dy = h(x) E[g(Y) \mid X = x]
\end{aligned}
$$

Evaluating at $X$ gives the random-variable identity $E[h(X) g(Y) \mid X] = h(X) E[g(Y) \mid X]$. $\blacksquare$

In particular, setting $g(Y) = 1$ gives $E[h(X) \mid X] = h(X)$: any function of $X$ alone is already known once $X$ is given.

In stochastic processes, this is why an **adapted process** $X_t$ (whose value at time $t$ is completely determined by the information $\mathcal F_t$ accumulated up to time $t$) pulls out of conditional expectations given $\mathcal F_t$, so $E[X_t X_{t+1} \mid \mathcal F_t] = X_t E[X_{t+1} \mid \mathcal F_t]$.

## 14.5 Law of Iterated Expectations (Tower Property)

**Theorem (Law of Iterated Expectations).** For any integrable function $g$ of $Y$,

$$
E[E[g(Y) \mid X]] = E[g(Y)]
$$

**Proof.** Because $E[g(Y) \mid X]$ is a function of $X$, its expectation integrates $E[g(Y) \mid X = x]$ against the marginal density $f_X(x)$. Substituting the definition of conditional expectation, recombining $f_{Y \mid X}(y \mid x) f_X(x) = f_{(X, Y)}(x, y)$, and integrating out $x$ (justified by Fubini's theorem since $g(Y)$ is integrable) yields

$$
\begin{aligned}
E[E[g(Y) \mid X]] &= \int_{\mathbb{R}^n} E[g(Y) \mid X = x] f_X(x) dx \\
&= \int_{\mathbb{R}^n} \int_{\mathbb{R}^m} g(y) f_{Y \mid X}(y \mid x) dy f_X(x) dx \\
&= \int_{\mathbb{R}^n} \int_{\mathbb{R}^m} g(y) f_{(X, Y)}(x, y) dy dx \\
&= \int_{\mathbb{R}^m} g(y) f_Y(y) dy = E[g(Y)]
\end{aligned}
$$

which completes the proof. $\blacksquare$

In practice, this lets us compute an expectation in two steps: first average $g(Y)$ with $X$ held fixed, then average that result over all values of $X$. Taking $g = \mathbf{1}_A$ also recovers the continuous **law of total probability** (see [5 Conditional Probability and Fundamental Theorems](05-conditional-probability-and-fundamental-theorems.md)),

$$
P(Y \in A) = E[P(Y \in A \mid X)] = \int_{\mathbb{R}^n} P(Y \in A \mid X = x) f_X(x) dx
$$

Two closely related forms are widely used:

- **Law of total expectation (events).** For any partition $B_1, \dots, B_n$ of $\Omega$ with $P(B_i) \gt 0$, $E[Y] = \sum_{i=1}^{n} E[Y \mid B_i] P(B_i)$.
- **Nested (conditional) tower property.** Conditioning on a larger information set $(X, Z)$ and then averaging out $Z$ given $X$ collapses to the smaller information set.

$$
E[E[g(Y) \mid X, Z] \mid X] = E[g(Y) \mid X]
$$

> [!NOTE]
> **Key idea**
>
> The average of the conditional averages equals the overall average, so $E[E[g(Y) \mid X]] = E[g(Y)]$. In measure-theoretic probability and stochastic processes, conditioning on a random variable $X$ generalizes to conditioning on a $\sigma$-algebra or filtration $\mathcal{F}_t$, and every property in this note carries over unchanged.





