# 20 Point Estimation Techniques

**Point estimation techniques** are methods to construct an estimator $\hat\theta$ of an unknown parameter $\theta$. For the criteria to compare estimators, see [19 Point Estimators](19-point-estimators.md).

This note gives two methods.

- **Maximum likelihood** uses only the data (sections 20.1 to 20.11).
- **Bayesian estimation** also uses prior information about $\theta$ (sections 20.12 to 20.17).

## 20.1 Motivation with a Simple Example

An observation $X$ takes values in $\lbrace 0, 1, 2 \rbrace$ with distribution $P_\theta$, and $\theta$ can only be $\theta_0$ or $\theta_1$. The table gives the probabilities $P_{\theta_j}(\lbrace i \rbrace)$.

| | $x = 0$ | $x = 1$ | $x = 2$ |
|---|---|---|---|
| $\theta = \theta_0$ | $0.8$ | $0.1$ | $0.1$ |
| $\theta = \theta_1$ | $0.2$ | $0.3$ | $0.5$ |

For the observed $x$, we select the $\theta$ with the larger probability in its column, that is, the $\theta$ for which the observed value is **most probable**.

- For $x = 0$, we select $\theta_0$, because $P_{\theta_0}(\lbrace 0 \rbrace) = 0.8 > P_{\theta_1}(\lbrace 0 \rbrace) = 0.2$.
- For $x = 1$ and $x = 2$, we select $\theta_1$, because $0.3 > 0.1$ and $0.5 > 0.1$.

This gives the estimator

$$
T(X) = \begin{cases}
\theta_0 & \text{if } X = 0 \\
\theta_1 & \text{if } X \neq 0
\end{cases}
$$

## 20.2 Likelihood Function

**Definition (likelihood function).** Let $(X_1, X_2, \dots, X_n)$ be a simple random sample of a population with distribution in $\mathcal{F} = \lbrace F_\theta \mid \theta \in \Theta \rbrace$. The **likelihood function** of $\theta$ is

$$
\ell(\theta; x_1, \dots, x_n) := f_\theta(x_1, \dots, x_n)
$$

where $f_\theta$ is the probability function of the sample if the population is **discrete**, and its density function if the population is **continuous**.

The formula is the same as for $f_\theta$, but the sample is **fixed** and $\theta$ **varies**. In the table of section 20.1, each row is a probability function of $x$, and each column is a likelihood function of $\theta$.

In the discrete case, $\ell(\theta; X)$ measures how probable the observed sample $X$ is for each $\theta$. It is **not** the probability that $\theta$ is the true value.

## 20.3 Maximum Likelihood Estimator

**Definition (maximum likelihood estimator).** The **maximum likelihood estimator** (MLE) is the value of $\theta$ that maximizes the likelihood function.

$$
\hat\theta_{\text{MLE}}(X) := \underset{\theta \in \Theta}{\arg\max} \ \ell(\theta; X)
$$

For example, $T(X)$ in section 20.1 is an MLE.

**Log-likelihood.** The logarithm is an increasing function, so the **log-likelihood** $\log \ell(\theta; X)$ has its maximum at the same $\theta$.

$$
\hat\theta_{\text{MLE}}(X) = \underset{\theta \in \Theta}{\arg\max} \ \log \ell(\theta; X)
$$

It is easier to use, because the likelihood of a simple random sample is a product, and the logarithm changes it into a sum.

$$
\log \ell(\theta; X) \stackrel{\text{i.i.d.}}{=} \sum_{i=1}^{n} \log f_\theta(X_i)
$$

These formulas assume that the maximum exists and is unique, which is not always true.

- **Existence.** We sometimes search the maximum in the closure $\bar\Theta \supseteq \Theta$ of $\Theta$ in $\mathbb{R}^k$. The maximum exists if $\bar\Theta$ is compact and $\ell(\cdot \ ; X)$ is continuous.
- **Uniqueness.** If more than one $\theta$ gives the maximum, each of them is an MLE, and we write

$$
\hat\theta_{\text{MLE}}(X) \in \underset{\theta \in \Theta}{\arg\max} \ \ell(\theta; X)
$$

## 20.4 Likelihood Equation

The method to find the MLE depends on the parameter space $\Theta$.

**Case 1 (finite $\Theta$).** If $\Theta = \lbrace \theta_1, \theta_2, \dots, \theta_k \rbrace$, we calculate each $\ell(\theta_i; X)$ and select the $\theta_i$ with the largest value, as in section 20.1.

**Case 2 (continuous $\Theta$).** If $\Theta \subseteq \mathbb{R}^k$ and $\ell(\theta; X)$ is differentiable in the interior $\operatorname{int}(\Theta)$, each maximum in the interior is a solution of the **likelihood equation**.

$$
\frac{\partial}{\partial \theta} \log \ell(\theta; X) = 0
$$

1. Make sure that $\ell(\theta; X)$ is differentiable for $\theta \in \operatorname{int}(\Theta)$.
2. Solve the likelihood equation.
3. Make sure that the solution is a maximum.
4. Examine the boundary points $\partial\Theta$ and the values at infinity, $\lVert \theta \rVert \to \infty$.

## 20.5 Efficiency and the MLE

**Proposition (an efficient estimator is the MLE).** Let $\Theta$ be one-dimensional, and let the regularity conditions of the Cramér-Rao bound be satisfied (see [19 Point Estimators](19-point-estimators.md)). If an unbiased and efficient estimator $T(X_1, \dots, X_n)$ of $\theta$ exists, then $T$ is the **only** MLE of $\theta$. For $g(\theta) = \theta$, this is

$$
T \in \mathcal{C}(g) \ \text{ and } \ \text{Eff} _ T^g(\theta) = 1 \ \text{ for every } \theta \in \Theta \quad \Longrightarrow \quad \hat\theta_{\text{MLE}} = T
$$

Thus two different criteria give the **same** estimator.

- **Efficiency** uses **average** properties over all the possible samples, which are no bias and the minimum possible variance.
- **Maximum likelihood** uses only the **observed sample**, and selects the $\theta$ that makes it most probable.

## 20.6 Invariance Property of the MLE

**Theorem (invariance property of the MLE).** If $\hat\theta$ is an MLE of $\theta$ and $g : \Theta \to \Xi$ is any function, then $g(\hat\theta)$ is an MLE of $\eta = g(\theta)$.

$$
\hat\eta_{\text{MLE}} = g(\hat\theta_{\text{MLE}})
$$

Thus we only evaluate $g$ at $\hat\theta$. This is useful to write the model with a different parameter. Unbiasedness does not have this property, because $g(\hat\theta)$ can be biased for $g(\theta)$ when $\hat\theta$ is unbiased for $\theta$.

The theorem needs a likelihood for $\eta$. More than one $\theta$ can give the same $\eta$, so we use the largest likelihood of these $\theta$.

**Definition (induced likelihood).** Let $g : \Theta \to \Xi$ be a (measurable) function, and let $\ell(\theta; x)$ be the original likelihood. The **induced likelihood** of $\eta \in \Xi$ is

$$
\ell^\ast(\eta; x) := \sup_{\lbrace \theta : g(\theta) = \eta \rbrace} \ell(\theta; x)
$$

This invariance is about transformations of the **parameter**. The invariant estimators of [19 Point Estimators](19-point-estimators.md) are about transformations of the **data**.

## 20.7 Why Asymptotic Properties

Estimators usually become better as the sample grows. **Asymptotic properties** measure this improvement for $n \to \infty$, so that we can use it.

- **Consistency.** With sufficient data, the estimate is near the true parameter.
- **Asymptotic normality.** We can construct approximate confidence intervals and hypothesis tests without the exact distribution of the estimator (see [18 Confidence Intervals](18-confidence-intervals.md)).
- **Asymptotic efficiency.** The comparison of the limit variance with the Cramér-Rao bound shows how much of the statistical information we use.

The MLE is popular because, under regularity conditions, it has the three properties, with the minimum variance in the limit.

## 20.8 Consistency from the Likelihood Equation

A **root of the likelihood equation** (RLE) is a solution $\hat\theta_n$ of the equation of section 20.4 for a sample of size $n$.

**Theorem (consistency from the RLE).** Let $\Theta$ be an open interval of $\mathbb{R}$, and let $\log f_\theta(x)$ be differentiable with respect to $\theta$ and sufficiently regular. Then, for every $\theta \in \Theta$, **there is** a sequence $\hat\theta_n$ that is an RLE with probability that tends to $1$,

$$
P_\theta\left( \sum_{i=1}^{n} \frac{\partial}{\partial \theta} \log \ell(\hat\theta_n; X_i) = 0 \right) \xrightarrow[n \to \infty]{} 1
$$

and that converges in probability to the true parameter,

$$
\hat\theta_n \xrightarrow[n \to \infty]{P_\theta} \theta
$$

- **Only useful with a unique root.** The theorem does not say which root is consistent. If there is more than one root, the selection of $\hat\theta_n$ can depend on the unknown $\theta$.
- **Use in practice.** It is usually easier to prove the consistency of the MLE for each particular case. This theorem is a first step to more precise results, such as the theorem of section 20.9.

## 20.9 Asymptotic Normality of the MLE

**Theorem (asymptotic normality of the MLE).** Let $\Theta$ be an open interval of $\mathbb{R}$, and let the density $f_\theta$ satisfy these regularity conditions.

1. The third derivative $\partial_\theta^3 \log f_\theta(x)$ exists and is bounded by a function $K(x)$ with $E_\theta[K(X)] \lt \infty$.
2. These two expected values are zero, $E_\theta[\partial_\theta \log f_\theta(X)] = 0$ and $E_\theta\left[ \frac{1}{f_\theta(X)} \partial_\theta^2 f_\theta(X) \right] = 0$.
3. The Fisher information of one observation, $\mathcal{I} _ 1(\theta) = E _ \theta\left[ (\partial _ \theta \log f _ \theta(X _ 1))^2 \right]$, is positive.

Then, for **every** consistent sequence $\hat\theta_n$ of roots of the likelihood equation,

$$
\sqrt{n} \ (\hat\theta_n - \theta) \xrightarrow{d} N(0, \mathcal{I}_1(\theta)^{-1})
$$

- **Use in practice.** The limit distribution is normal with asymptotic variance $\mathcal{I}_1(\theta)^{-1}$. Thus, for large $n$, $\hat\theta_n$ is approximately $N\left(\theta, \frac{1}{n \mathcal{I}_1(\theta)}\right)$, and more information gives a more precise estimate.
- **For every sequence.** Section 20.8 says that **there is** a consistent sequence of roots. This theorem is true for **every** one of them.

## 20.10 Asymptotic Efficiency of the MLE

**Definition (asymptotically normal and consistent).** A sequence of estimators $T_n$ is **asymptotically normal and consistent** for $\theta$ if there is a sequence $\sigma_n(\theta) \gt 0$, with $\sigma_n(\theta) \to 0$ as $n \to \infty$, such that

$$
\frac{T_n - \theta}{\sigma_n(\theta)} \xrightarrow{d} N(0, 1)
$$

Intuitively, $T_n$ is approximately $N(\theta, \sigma_n^2(\theta))$ for large $n$. This distribution concentrates at $\theta$ when $\sigma_n(\theta) \to 0$, so $T_n$ is consistent.

**Definition (asymptotic efficiency).** For these sequences, the **asymptotic efficiency** is the ratio of the Cramér-Rao bound to the asymptotic variance.

$$
\text{Eff} _ n^{\text{asym}}(\theta) := \frac{1 / (n \mathcal{I}_1(\theta))}{\sigma_n^2(\theta)}
$$

This is the efficiency of [19 Point Estimators](19-point-estimators.md), but with the **asymptotic variance** $\sigma_n^2(\theta)$ in place of the real variance $V_\theta[T_n]$.

**The MLE.** By the theorem of section 20.9, a consistent sequence $\hat\theta_n$ of roots of the likelihood equation satisfies the first definition with $\sigma_n^2(\theta) = \frac{1}{n \mathcal{I}_1(\theta)}$. Its asymptotic efficiency is thus $1$, so under the regularity conditions the MLE is **asymptotically efficient**. It reaches the Cramér-Rao bound in the limit.

## 20.11 Observations on Asymptotic Efficiency

**Superefficiency.** Some sequences of estimators, which are not very good in general, have an asymptotic efficiency **larger than** $1$ at isolated values of $\theta$. An example is the estimator of Hodges. This has no practical importance, because these values of $\theta$ are a set of measure zero.

**Several parameters.** Let $\theta = (\theta_1, \dots, \theta_k)$, and let $\mathcal{I}_1(\theta)$ be the Fisher information **matrix** of one observation. Under similar conditions,

$$
\sqrt{n} \ (\hat\theta_n - \theta) \xrightarrow{d} N_k(0, \mathcal{I}_1(\theta)^{-1})
$$

where $0$ is the zero vector of dimension $k$. The vector of MLEs is thus asymptotically normal in $k$ dimensions, with the minimum variance in the limit.

## 20.12 Introduction to Bayesian Estimation

The MLE maximizes the likelihood. In the **discrete case**, this is the probability of the **data given the parameter**.

$$
\max_{\theta \in \Theta} \ell(\theta; x) \qquad \text{with} \qquad \ell(\theta; x) = P_\theta(X = x) = P(X = x \mid \theta)
$$

**Bayesian estimation** uses the opposite direction, the probability of the **parameter given the data**.

$$
\max_{\theta_0 \in \Theta} P(\theta = \theta_0 \mid x)
$$

For this, $\theta$ is not a fixed value, but a **random variable** with a **prior distribution**. Bayes' theorem (see [5 Conditional Probability and Fundamental Theorems](05-conditional-probability-and-fundamental-theorems.md)) then gives

$$
\underbrace{P(\theta = \theta_0 \mid x)}_{\text{posterior}} = \underbrace{\frac{P(X = x \mid \theta = \theta_0)}{P(X = x)}}_{\text{likelihood ratio}} \cdot \underbrace{P(\theta = \theta_0)}_{\text{prior}} = \frac{\overbrace{P(X = x \mid \theta = \theta_0)}^{\text{likelihood}} \cdot \overbrace{P(\theta = \theta_0)}^{\text{prior}}}{\underbrace{P(X = x)}_{\text{evidence}}}
$$

- The **prior** is what we know about $\theta$ before the data.
- The **likelihood** is the probability of the data for the value $\theta_0$.
- The **evidence** is the total probability of the data. It does not depend on $\theta_0$, so it does not change the position of the maximum.
- The **posterior** is what we know about $\theta$ after the data.

## 20.13 Maximum a Posteriori Estimator

**Definition (MAP estimator).** The **maximum a posteriori** (MAP) estimator is the value of the parameter that maximizes the posterior distribution.

$$
\hat\theta_{\text{MAP}} := \underset{\theta \in \Theta}{\arg\max} \ \pi(\theta \mid x)
$$

We use this notation.

- $\pi(\theta)$ for the **prior** distribution of the parameter.
- $f_\theta(x) = \ell(\theta; x)$ for the **likelihood** function.
- $\pi(\theta \mid x)$ for the **posterior** distribution.
- $f(x) = \int_\Theta f_\theta(x) \pi(\theta) \ d\theta$ for the **evidence**, which is the marginal distribution of the data.

By **Bayes' theorem**, if $f(x) \gt 0$,

$$
\pi(\theta \mid x) = \frac{f_\theta(x) \pi(\theta)}{f(x)} = \frac{\ell(\theta; x) \pi(\theta)}{\int_\Theta \ell(\theta; x) \pi(\theta) \ d\theta}
$$

The evidence $f(x)$ does not depend on $\theta$, so we do not calculate the integral. We only maximize the likelihood multiplied by the prior.

$$
\hat\theta_{\text{MAP}} \in \underset{\theta \in \Theta}{\arg\max} \ \ell(\theta; x) \pi(\theta)
$$

## 20.14 Example of the MAP Estimator (Normal Posterior)

Let $X \sim N(\theta, \sigma_x^2)$ with $\sigma_x^2$ known. To estimate the mean $\theta$, we first find its posterior distribution given $X = x$. In the two cases below it is normal, and a normal density has its maximum at its mean, so $\hat\theta_{\text{MAP}}$ is the mean of the posterior.

**Normal prior.** If $\theta \sim N(\mu_0, \sigma_0^2)$, the posterior is also normal,

$$
\theta \mid X = x \ \sim \ N\left( \mu_P(x), \sigma_P^2 \right)
$$

with

$$
\mu_P(x) = \frac{\sigma_0^2}{\sigma_0^2 + \sigma_x^2} x + \frac{\sigma_x^2}{\sigma_0^2 + \sigma_x^2} \mu_0 \qquad \text{and} \qquad \sigma_P^2 = \frac{\sigma_x^2 \sigma_0^2}{\sigma_x^2 + \sigma_0^2}
$$

Thus $\hat\theta_{\text{MAP}} = \mu_P(x)$, a weighted average of the observation $x$ and the prior mean $\mu_0$. The one with the smaller variance has the larger weight.

**Non-informative prior.** If we have no prior information, we can use a uniform prior, $\theta \sim U(\Theta)$, that is, $\pi(\theta) = 1 / |\Theta|$ for every $\theta \in \Theta$. For $\Theta = \mathbb{R}$, the posterior is then normal,

$$
\theta \mid X = x \ \sim \ N\left( x, \sigma_x^2 \right)
$$

Thus $\hat\theta_{\text{MAP}} = x$, which is also the MLE. But $|\mathbb{R}|$ is infinite, so this prior is **improper** (see section 20.15).

## 20.15 Improper Prior and MLE-MAP Equivalence

**Definition (improper prior).** A prior $\pi(\theta)$ is **improper** if it is not a probability density function, but it is the density function of a $\sigma$-finite measure.

**Example (uniform prior in the real numbers).** The constant prior $\pi(\theta) = 1$ for $\theta \in \mathbb{R}$ is improper. It is the density of the Lebesgue measure in $\mathbb{R}$ (see [4 Measure Theory](04-measure-theory.md)), and its integral is infinite, not $1$.

**Corollary (MLE-MAP equivalence).** If the prior is uniform in $\Theta$, proper or improper, then

$$
\hat\theta_{\text{MAP}} = \hat\theta_{\text{MLE}}
$$

**Proof.** If $\pi(\theta) = c$ is a constant, it does not change the position of the maximum.

$$
\hat\theta_{\text{MAP}} = \underset{\theta}{\arg\max} \ c \cdot \ell(\theta; x) = \underset{\theta}{\arg\max} \ \ell(\theta; x) = \hat\theta_{\text{MLE}}
$$

Thus the MLE is the MAP estimator for the case with no prior information.

## 20.16 Conjugate Families

**Definition (conjugate family).** Let $\mathcal{F}$ be a class of distributions $f(x \mid \theta)$. A class $\Pi$ of prior distributions is a **conjugate family for** $\mathcal{F}$ if the posterior distribution is in $\Pi$ for every $f \in \mathcal{F}$, every $\pi \in \Pi$ and every $x$.

$$
\underbrace{\pi(\theta \mid x)}_{\in \Pi} = \frac{1}{\underbrace{\int_\Theta f(x \mid \theta) \pi(\theta) \ d\theta}_{\text{marginal}}} \ \underbrace{f(x \mid \theta)}_{\in \mathcal{F}} \ \underbrace{\pi(\theta)}_{\in \Pi} \qquad \forall \pi \in \Pi, \ \forall x
$$

Here $f(x \mid \theta)$ is the likelihood $f_\theta(x)$, and the marginal is the evidence $f(x)$ of section 20.13.

**Advantages of conjugate families.**

- **Simpler calculation.** The posterior has the same functional form as the prior, so it is sufficient to find its parameters.
- **Sequential update.** New data only **update** the parameters, and the posterior becomes the prior for the next data. This gives the parameters an intuitive interpretation.

## 20.17 Example of a Conjugate Family (Normal Prior and Posterior)

This example extends section 20.14 to a sample of size $n$, with $\sigma_x^2$ known.

**Model and prior.**

$$
X_1, \dots, X_n \mid \theta \ \overset{\text{iid}}{\sim} \ N(\theta, \sigma_x^2), \qquad \theta \sim N(\mu_0, \sigma_0^2)
$$

**Posterior.** The normal distribution is **conjugate for itself**, so the posterior is also normal,

$$
\theta \mid X = x \ \sim \ N\left( \mu_P(x; n), \sigma_P^2(n) \right)
$$

with

$$
\mu_P(x; n) = \frac{\frac{\sigma_x^2}{n} \mu_0 + \sigma_0^2 \bar{x}}{\frac{\sigma_x^2}{n} + \sigma_0^2} \qquad \text{and} \qquad \sigma_P^2(n) = \frac{\frac{\sigma_x^2}{n} \sigma_0^2}{\frac{\sigma_x^2}{n} + \sigma_0^2} \lt \sigma_0^2
$$

These are the formulas of section 20.14, with $\bar{x}$ in place of $x$ and $\sigma_x^2 / n$ in place of $\sigma_x^2$. The reason is that the likelihood, as a function of $\theta$, has the form of a normal density with mean $\bar{x}$ and variance $\sigma_x^2 / n$.

**Update of the parameters.** The data only change the two parameters of the prior.

$$
\mu_0 \to \mu_P(x; n) \qquad \text{and} \qquad \sigma_0^2 \to \sigma_P^2(n)
$$

- **The mean moves toward** $\bar{x}$. The posterior mean is a weighted average of the prior mean $\mu_0$ and the likelihood mean $\bar{x}$. The smaller variance gives the larger weight.
- **The precision increases.** The posterior variance is smaller than the variance of the prior and the variance of the likelihood, because the precisions (the inverses of the variances) are added.

$$
\frac{1}{\sigma_P^2(n)} = \frac{1}{\sigma_0^2} + \frac{n}{\sigma_x^2}
$$

**Convergence to the true value.** With more data, the posterior moves closer to the true value of $\theta$, and the effect of the prior disappears.

$$
\hat\theta_{\text{MAP}} = \mu_P(X; n) \xrightarrow{\text{a.s.}} \theta \qquad \text{as } n \to \infty
$$

The reason is that the weight of $\bar{X}_n$ converges to $1$, and $\bar{X}_n \xrightarrow{\text{a.s.}} \theta$ by the strong law of large numbers (see [12 Law of Large Numbers](12-law-of-large-numbers.md)). In general, the **Bayesian convergence theorems** give the conditions for this convergence, independently of the form of the prior.
