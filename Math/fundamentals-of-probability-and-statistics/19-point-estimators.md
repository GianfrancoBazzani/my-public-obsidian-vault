# 19 Point Estimators

**Point estimation** uses a sample to give **one value** as the estimate of an unknown parameter $\theta$. This note shows how to compare estimators (19.3 to 19.8), which properties a good estimator can have (19.9 to 19.16), and how to find the best unbiased estimator (19.17 to 19.24).

## 19.1 From Confidence Intervals to Point Estimators

The two methods estimate $\theta \in \Theta$ with a statistic $T(X)$ of the sample, but they give different results.

**Confidence interval.** The result is a **subset** of $\Theta$ that contains $\theta$ with high probability (see [18 Confidence Intervals](18-confidence-intervals.md)). For example, $T(X) = (T_1(X), T_2(X))$ gives its two limits.

$$
\theta \in \Theta \quad \xrightarrow[T(X)]{\text{confidence interval}} \quad \theta \in \Theta_c(T(X))
$$

**Point estimator.** The result is **one value** $\hat\theta$, which is our **best guess** for the true $\theta$.

$$
\theta \in \Theta \quad \xrightarrow[T(X)]{\text{point estimator}} \quad \hat\theta = T(X) \in \Theta
$$

## 19.2 Definition of Point Estimator

**Definition (point estimator).** A **point estimator** of $\theta \in \Theta$ is a statistic $T(X)$ that does not depend on $\theta$, assigns a value to each possible sample $X$, and is used to estimate $\theta$.

Only the **formula** of $T(X)$ must not contain $\theta$. Its **distribution** usually depends on $\theta$.

**Example.** For a population with mean $\mu$, these two statistics are point estimators of $\mu$.

- $T(X) = \bar X_n$ is a natural estimator.
- $T'(X) = \bar X_n + 2$ is a **bad** estimator, because its values are centered at $\mu + 2$.

The definition accepts the two, so we need a **criterion** to discard at least the bad estimators.

## 19.3 Loss Function

The error of an estimate is $|\hat\theta - \theta|$ in absolute value, but there are other ways to measure it.

**Definition (loss function).** A **loss function** $L : \Theta \times \Theta \to \mathbb{R}$ measures the error $L(\theta, \hat\theta)$ when we estimate $\theta$ with $\hat\theta$. It is **coherent** if it has these properties for all $\theta, \theta', \theta'' \in \Theta$.

- **Positivity.** The loss is never negative, $L(\theta, \theta') \ge 0$.
- **Equality.** A perfect estimate has no loss, $L(\theta, \theta') = 0$ if $\theta = \theta'$.
- **Monotonicity.** An estimate nearer to $\theta$ does not have a larger loss, $L(\theta, \theta') \le L(\theta, \theta'')$ if $\lVert \theta - \theta' \rVert \le \lVert \theta - \theta'' \rVert$.

**Observation.** We can also estimate a function $g(\theta)$, which does not have to be bijective.

## 19.4 Examples of Loss Functions

These loss functions are coherent, but they penalize the errors in different ways.

- **Quadratic loss**, $L(\theta, \hat\theta) = (\theta - \hat\theta)^2$. It penalizes **large errors more**. If the error doubles, the loss is $4$ times larger.
- **Absolute loss**, $L(\theta, \hat\theta) = |\theta - \hat\theta|$. It is **between the other two**. If the error doubles, the loss also doubles.
- **0-1 loss**, which is $0$ if $\theta = \hat\theta$ and $1$ if $\theta \ne \hat\theta$. It penalizes **all errors equally**.

> [!NOTE]
> **A loss function is not always a distance**
>
> The quadratic loss does not satisfy the triangle inequality of a metric space, because $L(0, 2) = 4$ is larger than $L(0, 1) + L(1, 2) = 2$.

## 19.5 Risk of a Point Estimator

The loss measures the error for **one** sample. To evaluate the estimator, we average the loss over **all the possible samples**.

**Definition (risk).** The **risk** of a point estimator $T$ is its expected loss, as a function of $\theta$.

$$
R_T(\theta) = E_\theta[L(\theta, T(X))] = \int L(\theta, T(x)) \ dF_\theta(x)
$$

Here $F_\theta$ is the distribution of the full sample $X$. For a coherent loss, the risk is never negative.

**Definition (partial order relation).** The estimator $T_1$ is **preferable** to $T_2$, written $T_1 \succ T_2$, if its risk is never larger and is smaller for at least one $\theta$.

$$
\forall \theta \in \Theta \quad R_{T_1}(\theta) \le R_{T_2}(\theta) \qquad \text{and} \qquad \exists \theta \in \Theta \quad R_{T_1}(\theta) \lt R_{T_2}(\theta)
$$

We write $T_1 \succeq T_2$ if $T_1 \succ T_2$ or $T_1 = T_2$. The order is **partial**, because two estimators are not comparable if each one has a smaller risk for some values of $\theta$.

## 19.6 Admissible Estimators

**Definition (admissible estimator).** Let $\mathcal{T}$ be the class of the estimators of $\theta$. An estimator $T$ is **admissible** if no other estimator is preferable to it, that is, if it is a **maximal** element of $\mathcal{T}$ for $\succeq$. If not, it is **inadmissible**.

There are usually **many** admissible estimators, so the risk alone does not select one. Even a constant $T(X) = \theta_0$, which ignores the data, is often admissible, because its risk at $\theta = \theta_0$ is $0$ and other estimators rarely equal that.

To select one, we could intersect the class $\mathcal{T}_{\text{ad}}$ of the admissible estimators with the class $\mathcal{T}^\star$ of the estimators with a desirable property.

$$
\mathcal{T} \longrightarrow \mathcal{T}_{\text{ad}} \longrightarrow \lbrace T^\ast \rbrace = \mathcal{T}_{\text{ad}} \cap \mathcal{T}^\star
$$

But it is difficult to list all the admissible estimators. Sections 19.7 and 19.8 give two practical methods.

## 19.7 Restriction of the Class of Estimators

The classical method inverts the two steps. We **first** restrict the class to $\mathcal{T}^\star$, and **then** look for the estimator with the minimum risk in it.

$$
\mathcal{T} \longrightarrow \mathcal{T}^\star \subset \mathcal{T} \quad \Longrightarrow \quad T^\ast = \max(\mathcal{T}^\star)
$$

The maximum for $\succeq$, if it exists, is preferable to all the others in $\mathcal{T}^\star$. Thus we compare only good candidates, and we expect that only one is admissible in $\mathcal{T}^\star$.

Some desirable properties are **unbiasedness**, **consistency**, **invariance** and **sufficiency**.

## 19.8 Reduction of the Risk to One Number

The second method summarizes each risk function in a number $r_T$ that does not depend on $\theta$.

$$
R_T(\theta) \quad \xrightarrow{\text{use the information of all } \theta \in \Theta} \quad r_T
$$

Two numbers are always comparable, so now all the estimators are also comparable.

$$
T_1 \gtrsim^r T_2 \quad \Longleftrightarrow \quad r_{T_1} \le r_{T_2} \qquad \text{for } T_1, T_2 \in \mathcal{T}
$$

This relation is a **total** (or linear) **preorder**, and not an order, because two different estimators can have the same $r_T$.

We select an estimator with the minimum $r_T$.

$$
T^\ast \in \underset{T \in \mathcal{T}}{\arg\min} \ r_T
$$

If the minimum is unique, we write $=$ and not $\in$. The **Bayes** and **minimax** criteria use this idea.

## 19.9 Unbiased Estimators

Unbiasedness is one of the most used properties in practice. If we repeat the experiment many times, the values of an unbiased estimator are centered at the true value of the parameter.

**Definition (bias).** The **bias** of $T$ as an estimator of $g(\theta)$ is

$$
B_T(\theta) = E_\theta[T] - g(\theta)
$$

**Definition (unbiased estimator).** The estimator $T$ is **unbiased** (or centered) for $g(\theta)$ if $B_T(\theta) = 0$ for every $\theta \in \Theta$, that is, if $E_\theta[T] = g(\theta)$.

## 19.10 Bias-Variance Decomposition

The **mean squared error** (MSE) of $T$ is its risk for the quadratic loss.

**Proposition (bias-variance decomposition).** For every estimator $T$ of $g(\theta)$,

$$
\text{MSE} _ T(\theta) := E_\theta[(T - g(\theta))^2] = V_\theta[T] + B_T^2(\theta)
$$

Thus the MSE of an unbiased estimator is its variance.

**Proof.** We write $T - g(\theta) = (T - E_\theta[T]) + B_T(\theta)$ and expand the square.

$$
\begin{aligned}
E_\theta[(T - g(\theta))^2] &= E_\theta[(T - E_\theta[T])^2] + 2 B_T(\theta) E_\theta[T - E_\theta[T]] + B_T^2(\theta) \\
&= V_\theta[T] + B_T^2(\theta)
\end{aligned}
$$

The middle term is $0$, because $E_\theta[T - E_\theta[T]] = 0$. $\blacksquare$

## 19.11 Observations on Unbiased Estimators

**Small samples.** The advantage of unbiased estimators is doubtful, because the variance usually contributes more to the MSE than the bias.

**Functions of an unbiased estimator.** If $T$ is unbiased for $\theta$ and $g$ is convex, then $g(T)$ is usually **biased** for $g(\theta)$. By Jensen's inequality (see [9 Expected Value](09-expected-value.md)),

$$
E_\theta[g(T)] \ge g(E_\theta[T]) = g(\theta)
$$

The two sides are equal only in special cases, for example if $g$ is linear.

**Example (mean of a population).** The estimator $T = \bar X_n$ is unbiased for $\mu$. The bad estimator $T' = \bar X_n + 2$ of section 19.2 has the same variance but bias $2$, so

$$
\text{MSE} _ {T'}(\theta) = V_\theta[T] + 4 \gt \text{MSE} _ T(\theta) \quad \text{for every } \theta \in \Theta
$$

Thus $T'$ is **biased** and, for the quadratic loss, **inadmissible**.

## 19.12 Consistent Estimators

If the sample is large, the values of a consistent estimator are near the true value of $g(\theta)$ with high probability.

**Definition (consistent estimator).** Let $T_n$ be the estimator for a sample of size $n$. The sequence $\lbrace T_n \rbrace$ is **consistent** for $g(\theta)$ if it converges in probability to $g(\theta)$ under $P_\theta$ (see [12 Law of Large Numbers](12-law-of-large-numbers.md)),

$$
T_n \xrightarrow{P_\theta} g(\theta) \quad \text{as } n \to \infty, \quad \text{for every } \theta \in \Theta
$$

**Example (mean of a population).** The estimator $\bar X_n$ is consistent for $\mu$ by the weak law of large numbers, that is, for every $\varepsilon \gt 0$ and $\theta \in \Theta$,

$$
P_\theta(|\bar X_n - \mu| \gt \varepsilon) \to 0 \quad \text{as } n \to \infty
$$

## 19.13 Strong Consistency and L² Consistency

Two stricter versions of consistency use other types of convergence, also for every $\theta \in \Theta$.

- **Strong consistency** uses almost sure convergence, $T_n \xrightarrow{\text{a.s.}} g(\theta)$ under $P_\theta$.
- **$L^2$ consistency** uses convergence in quadratic mean, $E_\theta[|T_n - g(\theta)|^2] \to 0$.

Each version implies consistency, the second by Chebyshev's inequality.

**Observation.** $L^2$ consistency means that the MSE converges to $0$. By the bias-variance decomposition, this is equivalent to

$$
V_\theta[T_n] \to 0 \quad \text{and} \quad B_{T_n}(\theta) \to 0 \quad \text{for every } \theta \in \Theta
$$

**Example (mean of a population).** If the variance $\sigma^2$ is finite, $\bar X_n$ is $L^2$ consistent for $\mu$, because

$$
V_\theta[\bar X_n] = \frac{\sigma^2}{n} \to 0 \quad \text{and} \quad B_{\bar X_n}(\theta) = E_\theta[\bar X_n] - \mu = 0
$$

## 19.14 Why Invariance

If we change the units or the origin of the data, a good estimate must change in the same way. **Invariance** makes this idea formal.

**Example (mean weight of a population).** We estimate the mean weight $\mu$ from a sample $X_1, \dots, X_n$ in kilograms, with $\hat\mu = \bar X_n$.

- **Change of scale.** In pounds, the data are $Y_i = 2.205 X_i$, so we expect $\hat\mu_{\text{lb}} = 2.205 \hat\mu_{\text{kg}}$.
- **Translation.** If the weighing scale always adds $2$ kg, the data are $Z_i = X_i + 2$, so we expect $\hat\mu_{\text{real}} = \hat\mu_{\text{measured}} - 2$.

The sample mean satisfies the two conditions, because $\bar Y_n = 2.205 \bar X_n$ and $\bar Z_n = \bar X_n + 2$.

## 19.15 Definition of Invariance

Let $\mathcal{X}$ be the sample space, and let $\mathcal{G}$ be a class of **invertible transformations** $g : \mathcal{X} \to \mathcal{X}$ of the data. Here $g$ is not the function $g(\theta)$ of the previous sections. The class $\mathcal{G}$ is a **group** under composition, that is, it contains $g_1 \circ g_2$ and $g^{-1}$ for all $g, g_1, g_2 \in \mathcal{G}$.

In the three definitions, the condition must be true for every $g \in \mathcal{G}$.

**Definition (invariant family of distributions).** The family $\mathcal{F} = \lbrace F_\theta : \theta \in \Theta \rbrace$ is **invariant** under $\mathcal{G}$ if there is a well-defined and injective function $\bar g : \Theta \to \Theta$, the related transformation of the parameter, such that

$$
X \sim F_\theta \quad \Rightarrow \quad g(X) \sim F_{\bar g(\theta)}
$$

**Definition (invariant decision problem).** The decision problem $(\mathcal{F}, L)$ is **invariant** under $\mathcal{G}$ if $\mathcal{F}$ is invariant and the loss does not change,

$$
L(\bar g(\theta), \bar g(\theta')) = L(\theta, \theta') \quad \text{for every } \theta, \theta' \in \Theta
$$

**Definition (invariant estimator).** The estimator $T : \mathcal{X} \to \Theta$ is **invariant** under $\mathcal{G}$ if

$$
T(g(x)) = \bar g(T(x)) \quad \text{for every } x \in \mathcal{X}
$$

Thus we get the same result if we transform the data and then estimate, or if we estimate and then transform the estimate.

## 19.16 Example of Invariance (Location Family)

**Family.** A **location family** contains all the translations of a fixed distribution $F$.

$$
\mathcal{F} = \lbrace F_\mu : \mu \in \mathbb{R} \rbrace, \qquad F_\mu(x) = F(x - \mu)
$$

Let $X_1, \dots, X_n$ be i.i.d. with distribution $F_\mu$. The group $\mathcal{G}$ contains the **translations** $g_c : \mathbb{R}^n \to \mathbb{R}^n$, which add the same constant $c \in \mathbb{R}$ to all the data.

$$
g_c(x) = x + c \mathbf 1_n, \qquad \mathbf 1_n = (1, \dots, 1)^\top
$$

Each $X_i + c$ has distribution $F_{\mu + c}$, so $\mathcal{F}$ is invariant with $\bar g_c(\mu) = \mu + c$.

**Decision problem.** It is invariant if the loss depends only on the difference, $L(\mu, a) = \ell(\mu - a)$ with $\ell$ non-negative and Borel measurable, because

$$
L(\bar g_c(\mu), \bar g_c(a)) = \ell((\mu + c) - (a + c)) = \ell(\mu - a) = L(\mu, a)
$$

**Estimator.** An estimator $T$ is invariant if and only if $T(g_c(x)) = T(x) + c$ for every $x$ and $c$. Every linear estimator $T_\beta(x) = \beta^\top x$ with coefficients that sum to one, $\beta^\top \mathbf 1_n = 1$, is invariant, because

$$
T_\beta(g_c(x)) = \beta^\top (x + c \mathbf 1_n) = \beta^\top x + c = T_\beta(x) + c
$$

For $\beta_i = 1/n$, we get the **sample mean** $\bar X_n$. If $\mu$ is the mean of $F_\mu$, then $\bar X_n$ is an invariant, unbiased and consistent estimator of $\mu$.

## 19.17 Choice of the Restriction

We now apply the method of section 19.7. The restriction must exclude unreasonable estimators, such as the constant $T(X) = \theta_0$ of section 19.6.

- **Unbiasedness**, $E_\theta[T] = g(\theta)$, can be examined for every estimator with finite expected value and every sample size.
- **Consistency**, $T_n \xrightarrow{P_\theta} g(\theta)$, is usually true for all the reasonable estimators, so it does not select one.
- **Invariance** is useful if the problem has natural transformations, such as a change of units. It leads to the **Pitman estimators**.

The next sections use unbiasedness.

## 19.18 Uniformly Minimum-Variance Unbiased Estimator (UMVUE)

**Definition (class of unbiased estimators).** The class of the unbiased estimators of $g(\theta)$ with finite second moment is

$$
\mathcal{C}(g) := \lbrace T \in \mathcal{T} : E_\theta[T] = g(\theta) \text{ and } E_\theta[T^2] \lt \infty \text{ for every } \theta \in \Theta \rbrace
$$

In this class the bias is $0$, so the risk for the quadratic loss is the variance, $R_T(\theta) = V_\theta[T]$ (section 19.10).

**Definition (UMVUE).** An estimator $T^\ast \in \mathcal{C}(g)$ is the **uniformly minimum-variance unbiased estimator** (UMVUE) of $g(\theta)$ if

$$
V_\theta[T^\ast] \le V_\theta[T] \quad \text{for every } \theta \in \Theta \text{ and every } T \in \mathcal{C}(g)
$$

Here **uniformly** means that the same $T^\ast$ has the minimum variance for every $\theta$. Thus the UMVUE, if it exists, is $T^\ast = \max(\mathcal{C}(g))$ for the partial order $\succeq$.

## 19.19 Uniqueness of the UMVUE

**Proposition (uniqueness of the UMVUE).** If a UMVUE of $g(\theta)$ exists, it is essentially unique. That is, if $T_1$ and $T_2$ are both UMVUE of $g(\theta)$, then

$$
P_\theta(T_1 = T_2) = 1 \quad \text{for every } \theta \in \Theta
$$

Thus, if a UMVUE exists, the restriction $\mathcal{T}^\star = \mathcal{C}(g)$ selects only one estimator, which solves the initial problem.

**Observation.** Two theorems help us to find it.

- The **Rao-Blackwell theorem**, together with the concept of sufficiency, lets us construct the UMVUE in many cases.
- The **Lehmann-Scheffé theorem** gives sufficient conditions for an unbiased estimator to be the UMVUE.

## 19.20 Lower Bounds of the Variance

The variance of the UMVUE is the smallest possible variance in $\mathcal{C}(g)$. If we do not know the UMVUE, we can often find a **lower bound** $c(\theta)$ of the variance.

$$
c(\theta) \le V_\theta[T] \quad \text{for every } \theta \in \Theta \text{ and every } T \in \mathcal{C}(g)
$$

The bound has two uses.

- **To show that an estimator is the UMVUE.** If $\tilde T \in \mathcal{C}(g)$ and $V_\theta[\tilde T] = c(\theta)$ for every $\theta \in \Theta$, then $\tilde T$ is the UMVUE. The converse is not always true (see section 19.24).
- **To decide if we replace an estimator.** If $V_\theta[T]$ is much larger than $c(\theta)$, it can be useful to look for another one. If it is near $c(\theta)$, the possible improvement is small.

## 19.21 Regularity Conditions

The **Cramér-Rao bound** (section 19.23) is a lower bound of the variance that needs some conditions.

Let $X = (X_1, \dots, X_n)$ be a simple random sample of a population with distribution in $\mathcal{F} = \lbrace F_\theta : \theta \in \Theta \rbrace$, let $f_\theta(x)$ be the joint density of the sample, and let $T$ be an estimator. The **$T$-regularity conditions** are

1. $\Theta$ is an open interval of $\mathbb{R}$.
2. The derivative $\frac{\partial}{\partial \theta} f_\theta(x)$ exists for every $x \in \mathcal{X}$ and $\theta \in \Theta$.
3. The integral of this derivative is $0$ for every $\theta \in \Theta$.

$$
\int_{\mathcal{X}} \frac{\partial}{\partial \theta} f_\theta(x) \ dx = 0
$$

4. For $T(x) f_\theta(x)$, we can exchange the derivative and the integral.

$$
\frac{\partial}{\partial \theta} \int_{\mathcal{X}} T(x) f_\theta(x) \ dx = \int_{\mathcal{X}} T(x) \frac{\partial}{\partial \theta} f_\theta(x) \ dx
$$

**Observation.** Only condition 4 depends on $T$. Condition 3 is the same exchange for $f_\theta(x)$ alone, because the integral of a density is always $1$ and thus $\frac{\partial}{\partial \theta} \int_{\mathcal{X}} f_\theta(x) \ dx = \frac{\partial}{\partial \theta} 1 = 0$.

## 19.22 Fisher Information

**Definition (Fisher information).** The **Fisher information** of a sample of size $n$ is

$$
\mathcal{I}(\theta) := E_\theta\left[ \left( \frac{\partial}{\partial \theta} \log f_\theta(X_1, \dots, X_n) \right)^2 \right]
$$

It measures how much information the sample gives about $\theta$. The derivative of the logarithm is the **relative rate of change** of the density when $\theta$ changes.

$$
\frac{\partial}{\partial \theta} \log f_\theta = \frac{1}{f_\theta} \frac{\partial f_\theta}{\partial \theta}
$$

- If $f_\theta$ changes **slowly**, near values of $\theta$ give almost the same data, so the sample gives little information and $\mathcal{I}(\theta)$ is small.
- If $f_\theta$ changes **quickly**, the data help us to distinguish near values of $\theta$, so $\mathcal{I}(\theta)$ is large.

The Fisher information is **additive** for independent samples. Under the regularity conditions, a simple random sample of size $n$ gives $n$ times the information of one observation. It is also related to the **Kullback-Leibler divergence**, which measures how different two distributions are.

## 19.23 Cramér-Rao Inequality

**Theorem (Cramér-Rao inequality).** Under the regularity conditions, if $T \in \mathcal{C}(g)$, then

$$
V_\theta[T] \ \mathcal{I}(\theta) \ge [g'(\theta)]^2 \quad \text{for every } \theta \in \Theta
$$

If $\mathcal{I}(\theta) \gt 0$, this gives the **Cramér-Rao bound**

$$
V_\theta[T] \ge \frac{[g'(\theta)]^2}{\mathcal{I}(\theta)}
$$

The two sides are equal for every $\theta \in \Theta$ if and only if there is a function $k(\theta)$ such that, with probability $1$,

$$
T(X_1, \dots, X_n) = g(\theta) + k(\theta) \frac{\partial}{\partial \theta} \log f_\theta(X_1, \dots, X_n) \quad \text{for every } \theta \in \Theta
$$

For $g(\theta) = \theta$, the bound is $1 / \mathcal{I}(\theta)$. If the sample gives more information, the bound is smaller, so a more precise estimator is possible.

## 19.24 Efficient Estimators

**Definition (efficiency).** Under the conditions of the Cramér-Rao inequality, the **efficiency** of an unbiased estimator $T$ of $g(\theta)$ is the ratio of the Cramér-Rao bound to its variance.

$$
\text{Eff} _ T^g(\theta) := \frac{[g'(\theta)]^2 / \mathcal{I}(\theta)}{V_\theta[T]} \in [0, 1]
$$

**Definition (efficient estimator).** The estimator $T$ is **efficient** if its efficiency is $1$ for every $\theta \in \Theta$, that is, if its variance is always equal to the bound.

Efficiency is a frequent measure of the quality of an estimator, and it quickly identifies optimal estimators. If every $T \in \mathcal{C}(g)$ satisfies the regularity conditions, the Cramér-Rao bound is a lower bound $c(\theta)$ of section 19.20, so an efficient estimator is the UMVUE. But the UMVUE is not always efficient, because it does not always reach the bound.

**Observation.** The Cramér-Rao bound also has a version for a parameter with several dimensions, $\theta = (\theta_1, \dots, \theta_k)$, with similar regularity conditions.
