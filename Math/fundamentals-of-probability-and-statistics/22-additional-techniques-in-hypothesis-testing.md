# 22 Additional Techniques in Hypothesis Testing

This note adds three topics to the classical theory of tests (see [21 Hypothesis Testing](21-hipotesis-testing.md)). It shows that tests and confidence regions are equivalent (22.1 to 22.8), introduces the Bayesian approach to tests, with the Bayes factor and a decision rule (22.9 to 22.16), and defines the credible regions, which are the Bayesian equivalent of the confidence regions (22.17 to 22.22).

## 22.1 Connection with Confidence Intervals

Let $X_1, X_2, \dots, X_n$ be i.i.d. with distribution $N(\mu, \sigma^2)$, where $\sigma$ is **unknown**. We consider the **two-sided test** with significance level $\alpha$

$$
H_0 : \mu = \mu_0 \qquad \text{vs} \qquad H_1 : \mu \neq \mu_0
$$

Under $H_0$, we know the distribution of the t statistic (see [18 Confidence Intervals](18-confidence-intervals.md)).

$$
\frac{\bar X_n - \mu_0}{S / \sqrt{n}} \sim t_{n-1}
$$

The **t test** accepts $H_0$ if the observed value is between $-t_{n-1; \alpha/2}$ and $t_{n-1; \alpha/2}$, that is, if

$$
\bar x_n \in \left[ \mu_0 - t_{n-1; \alpha/2} \frac{s}{\sqrt{n}}, \ \mu_0 + t_{n-1; \alpha/2} \frac{s}{\sqrt{n}} \right]
$$

This condition only limits the distance between $\bar x_n$ and $\mu_0$, so we can exchange the two values. Equivalently,

$$
\mu_0 \in \left[ \bar x_n - t_{n-1; \alpha/2} \frac{s}{\sqrt{n}}, \ \bar x_n + t_{n-1; \alpha/2} \frac{s}{\sqrt{n}} \right]
$$

This is the **confidence interval** for $\mu$ with confidence level $1 - \alpha$ when $\sigma$ is unknown. It thus contains exactly the values $\mu_0$ that the t test accepts at the level $\alpha$.

## 22.2 Relation between Acceptance and Confidence Regions

The connection of section 22.1 is general. A test for each $\theta_0$ gives a confidence region, and a confidence region gives a test for each $\theta_0$.

**Definition (acceptance region).** For each $\theta_0 \in \Theta$, let $\varphi_{\theta_0}$ be a test of $H_0 : \theta = \theta_0$, randomized or not. Its **acceptance region** is

$$
A(\theta_0) := \lbrace x \in \mathcal{X} \mid \varphi_{\theta_0}(x) \neq 1 \rbrace
$$

- **Nonrandomized test.** $A(\theta_0)$ is the complement of the rejection region, so we accept $H_0$ exactly when $x \in A(\theta_0)$.
- **Randomized test.** $A(\theta_0)$ also contains the samples with $0 \lt \varphi_{\theta_0}(x) \lt 1$, for which we can accept or reject $H_0$ (see [21 Hypothesis Testing](21-hipotesis-testing.md)). Outside $A(\theta_0)$ we always reject it.

**Theorem (from tests to a confidence region).** For each $\theta_0 \in \Theta$, let $\varphi_{\theta_0}$ be a test of $H_0 : \theta = \theta_0$ with significance level $\alpha$ and acceptance region $A(\theta_0)$. For each sample $x \in \mathcal X$, we define

$$
C(x) := \lbrace \theta \in \Theta \mid x \in A(\theta) \rbrace
$$

Then $C(X)$ is a **confidence region** for $\theta$ with confidence level $1 - \alpha$ (see [18 Confidence Intervals](18-confidence-intervals.md)). If the tests are nonrandomized and all have size exactly $\alpha$, then $C(X)$ contains $\theta$ with probability exactly $1 - \alpha$, for every $\theta \in \Theta$.

**Proposition (from a confidence region to tests).** Let $C(X)$ be a confidence region for $\theta$ with confidence level $1 - \alpha$. For each $\theta_0 \in \Theta$, we define

$$
A(\theta_0) := \lbrace x \in \mathcal X \mid \theta_0 \in C(x) \rbrace
$$

Then the test that rejects $H_0 : \theta = \theta_0$ when $x \notin A(\theta_0)$ has significance level $\alpha$. Its size is exactly $\alpha$ if $C(X)$ contains $\theta_0$ with probability exactly $1 - \alpha$ under $H_0$.

**Why it works.** By the two definitions, $x \in A(\theta)$ is equivalent to $\theta \in C(x)$.

**Two views of the same relation.**

- $A(\theta_0)$ fixes the **parameter** and contains **samples**, so $A(\theta_0) \subseteq \mathcal X$.
- $C(x)$ fixes the **sample** and contains **parameters**, so $C(x) \subseteq \Theta$. It is not the critical region $C$ of a test.

## 22.3 Proof of the Relation

**Proof of the theorem.** We fix $\theta_0 \in \Theta$. Only $\theta_0$ satisfies $H_0$, so the size of the test is its power at $\theta_0$, without a supremum. Outside $A(\theta_0)$ the test always rejects $H_0$, so

$$
P_{\theta_0}(X \notin A(\theta_0)) \le E_{\theta_0}[\varphi_{\theta_0}(X)] \le \alpha \quad \Longrightarrow \quad P_{\theta_0}(X \in A(\theta_0)) \ge 1 - \alpha
$$

By the definition of $C(X)$, the events $\lbrace \theta_0 \in C(X) \rbrace$ and $\lbrace X \in A(\theta_0) \rbrace$ are equal. Thus

$$
P_{\theta_0}(\theta_0 \in C(X)) \ge 1 - \alpha
$$

This is true for every $\theta_0 \in \Theta$, so $C(X)$ is a confidence region with confidence level $1 - \alpha$.

$$
\inf_{\theta \in \Theta} P_\theta(\theta \in C(X)) \ge 1 - \alpha
$$

**Exact level.** The two conditions of the second part change the first two inequalities into equalities.

- If the test is **nonrandomized**, it rejects $H_0$ only outside $A(\theta_0)$, so the first one is an equality.
- If its **size is exactly $\alpha$**, the second one is an equality.

The probability is then exactly $1 - \alpha$ for every $\theta_0 \in \Theta$. $\blacksquare$

**The proposition.** The same equality of events gives the probability of a type I error.

$$
P_{\theta_0}(X \notin A(\theta_0)) = P_{\theta_0}(\theta_0 \notin C(X)) \le \alpha
$$

## 22.4 Connection with Neyman's Method

In many problems, a statistic $T = T(X_1, X_2, \dots, X_n)$ and two **limit functions** $c_1(\theta) \lt c_2(\theta)$ define the acceptance regions.

$$
A(\theta) = \lbrace x \in \mathcal X \mid c_1(\theta) \le T(x) \le c_2(\theta) \rbrace
$$

For each $\theta \in \Theta$, we select the limits such that

$$
P_\theta\left( c_1(\theta) \le T(X) \le c_2(\theta) \right) \ge 1 - \alpha
$$

The test that rejects $H_0 : \theta = \theta_0$ when $T(x)$ is outside $[c_1(\theta_0), c_2(\theta_0)]$ thus has significance level $\alpha$.

**Confidence region.** By the theorem of section 22.2, the corresponding confidence region with confidence level $1 - \alpha$ is

$$
C(x) = \lbrace \theta \in \Theta \mid x \in A(\theta) \rbrace = \lbrace \theta \in \Theta \mid c_1(\theta) \le T(x) \le c_2(\theta) \rbrace
$$

This is the region of **Neyman's method** (see [18 Confidence Intervals](18-confidence-intervals.md)), so that method is a particular case of the relation between tests and confidence regions.

We can also write the region as an intersection.

$$
C(x) = \lbrace \theta \in \Theta \mid c_1(\theta) \le T(x) \rbrace \cap \lbrace \theta \in \Theta \mid T(x) \le c_2(\theta) \rbrace
$$

Each set contains only one limit function, so we can solve the two inequalities separately.

## 22.5 Inversion of the Limit Functions

We assume that $\theta$ is one-dimensional and that $c_1$ and $c_2$ are **continuous** and **strictly increasing**, so they are **invertible**. As in [18 Confidence Intervals](18-confidence-intervals.md), we define

$$
\theta_1(t) := c_2^{-1}(t) \qquad \text{and} \qquad \theta_2(t) := c_1^{-1}(t)
$$

An increasing function keeps the direction of an inequality, so each set of the intersection gives one limit for $\theta$.

$$
c_1(\theta) \le T \ \Longleftrightarrow \ \theta \le \theta_2(T) \qquad \text{and} \qquad T \le c_2(\theta) \ \Longleftrightarrow \ \theta_1(T) \le \theta
$$

The probability is thus the one that we selected in section 22.4.

$$
P_\theta\left( \theta_1(T(X)) \le \theta \le \theta_2(T(X)) \right) = P_\theta\left( c_1(\theta) \le T(X) \le c_2(\theta) \right) \ge 1 - \alpha
$$

For the observed sample $x$, the region is a **confidence interval** for $\theta$ with confidence level $1 - \alpha$.

$$
C(x) = [\theta_1(T(x)), \ \theta_2(T(x))]
$$

**Generalized inverse.** If $c_1$ and $c_2$ are only non-decreasing, or if they have jumps, the inverses do not always exist. We then use

$$
\theta_1(t) := \inf \lbrace \theta \in \Theta \mid c_2(\theta) \ge t \rbrace \qquad \text{and} \qquad \theta_2(t) := \sup \lbrace \theta \in \Theta \mid c_1(\theta) \le t \rbrace
$$

The infimum is in its set if $c_2$ is **right-continuous**, and the supremum is in its set if $c_1$ is **left-continuous**. If not, the closed interval can only add end points to $C(x)$, so its level is still at least $1 - \alpha$.

## 22.6 Graphical Interpretation

The figure shows the two regions for increasing limit functions $c_1$ and $c_2$. The band between them contains the points $(\theta, T(x))$ for which the test of the value $\theta$ accepts the sample $x$.

![Increasing curves c1 and c2 as functions of θ, with the band between them. The vertical cut of the band at θ0 = 8, from 4.36 to 5.36, is the acceptance region. The horizontal cut at the observed value t = 4, from θ1 = 4.38 to θ2 = 6.97, is the confidence region, which does not contain θ0](Attachments/acceptance-confidence-duality.svg)

- **Vertical cut at $\theta_0$.** It gives the values of $T$ for which we accept $H_0 : \theta = \theta_0$. The acceptance region $A(\theta_0)$ contains the samples whose $T(x)$ is in this segment.
- **Horizontal cut at $t = T(x_0)$.** For the observed sample $x_0$, it gives the values of $\theta$ that the tests accept, which are the confidence region $C(x_0) = [\theta_1(t), \theta_2(t)]$.

The point $(\theta_0, t)$ is in the band exactly when $x_0 \in A(\theta_0)$, or equivalently when $\theta_0 \in C(x_0)$. In the figure it is below the band, so the test rejects $H_0 : \theta = \theta_0$, and $C(x_0)$ does not contain $\theta_0$.

## 22.7 Example of a Confidence Interval from a Test (Normal Mean)

We apply the theorem of section 22.2 to the two-sided t test of section 22.1, for a normal population with **unknown** $\sigma$.

**Step 1. Acceptance region.** We fix $\mu_0$. The t test of $H_0 : \mu = \mu_0$ with level $\alpha$ accepts the samples in

$$
A(\mu_0) = \left\lbrace x \in \mathcal X \mid \mu_0 - t_{n-1; \alpha/2} \frac{s}{\sqrt{n}} \le \bar x_n \le \mu_0 + t_{n-1; \alpha/2} \frac{s}{\sqrt{n}} \right\rbrace
$$

**Step 2. Confidence region.** We fix the sample $x$ and find the values of $\mu$ that the tests accept.

$$
C(x) = \lbrace \mu \in \mathbb R \mid x \in A(\mu) \rbrace = \left\lbrace \mu \in \mathbb R \mid \bar x_n - t_{n-1; \alpha/2} \frac{s}{\sqrt{n}} \le \mu \le \bar x_n + t_{n-1; \alpha/2} \frac{s}{\sqrt{n}} \right\rbrace
$$

This is the confidence interval of section 22.1.

**Exact level.** The test is nonrandomized. Its size is exactly $\alpha$ for every $\mu_0$, because the distribution $t_{n-1}$ does not depend on the unknown $\sigma$. The confidence level is thus exactly $1 - \alpha$.

**Difference from Neyman's method.** In that method, the limits of the statistic are functions of only the parameter. Here the limits of $\bar x_n$ also contain $s$, but the theorem is still applicable, because it is true for all acceptance regions.

## 22.8 Example of a Test from a Confidence Interval (Normal Variance)

We now go in the opposite direction, with the proposition of section 22.2. The population is normal with **unknown** $\mu$.

**Step 1. Confidence interval.** For the observed $s^2$, the confidence interval for $\sigma^2$ with confidence level $1 - \alpha$ is (see [18 Confidence Intervals](18-confidence-intervals.md))

$$
C(x) = \left[ \frac{(n-1) s^2}{\chi_{n-1; \alpha/2}^2}, \ \frac{(n-1) s^2}{\chi_{n-1; 1 - \alpha/2}^2} \right]
$$

**Step 2. Test.** We consider the hypotheses

$$
H_0 : \sigma = \sigma_0 \qquad \text{vs} \qquad H_1 : \sigma \neq \sigma_0
$$

The nonrandomized test with level $\alpha$ accepts $H_0$ when $\sigma_0^2 \in C(x)$.

**Step 3. Acceptance region.** We solve the two inequalities for the statistic that contains $s^2$.

$$
A(\sigma_0) = \left\lbrace x \in \mathcal X \mid \chi_{n-1; 1 - \alpha/2}^2 \le \frac{(n-1) s^2}{\sigma_0^2} \le \chi_{n-1; \alpha/2}^2 \right\rbrace
$$

Under $H_0$, this statistic has distribution $\chi_{n-1}^2$ for every $\mu$, so the size of the test is exactly $\alpha$.

**Other tests.** In the same way, **each confidence interval or region** gives a test. For example, the confidence region for the mean and the variance gives a test of the two parameters at the same time.

$$
H_0 : \mu = \mu_0 \ \text{ and } \ \sigma = \sigma_0 \qquad \text{vs} \qquad H_1 : \mu \neq \mu_0 \ \text{ or } \ \sigma \neq \sigma_0
$$

The test accepts $H_0$ when the point $(\mu_0, \sigma_0^2)$ is in the region. The region joins a condition for the mean with level $1 - \alpha$ and a condition for the variance with level $1 - \beta$, which are independent. Its level is thus $(1 - \alpha)(1 - \beta)$, so the size of the test is $1 - (1 - \alpha)(1 - \beta)$ and not $\alpha$.

## 22.9 Motivation for Bayesian Tests

The likelihood ratio test (see [21 Hypothesis Testing](21-hipotesis-testing.md)) compares **maxima** of the likelihood.

$$
\Lambda(x) = \frac{\sup_{\theta \in \Theta_0} \ell(\theta; x)}{\sup_{\theta \in \Theta} \ell(\theta; x)} = \frac{\sup_{\theta \in \Theta_0} f_\theta(x)}{\sup_{\theta \in \Theta} f_\theta(x)}
$$

This has two limitations.

- It can favor **more complex models**, because a larger set of parameters never has a smaller maximum.
- It does not use **prior information** about $\theta$.

The **Bayesian** idea is to compare **averages** of the likelihood under each hypothesis, and not maxima. The weights of the average come from a prior distribution of $\theta$ (see [20 Point Estimation Techniques](20-point-estimation-techniques.md)).

## 22.10 Bayes Factor

Let $\Pi$ be the prior probability measure on $\Theta$, and let $H_j$ be the hypothesis $\theta \in \Theta_j$ for $j \in \lbrace 0, 1 \rbrace$, where $\Theta_0$ and $\Theta_1$ are disjoint and $\Theta = \Theta_0 \cup \Theta_1$.

**Definition (prior and posterior probability of a hypothesis).** The **prior probability** of $H_j$ is $\pi_j := \Pi(\Theta_j)$. By Bayes' theorem, its **posterior probability** for the observed sample $x$ is

$$
\hat\pi_j(x) := \frac{1}{m(x)} \int_{\Theta_j} f_\theta(x) \ d\Pi(\theta) \qquad \text{with} \qquad m(x) := \int_\Theta f_\theta(x) \ d\Pi(\theta)
$$

Here $m(x)$ is the **evidence**, and we assume that $m(x) \gt 0$. The **odds** of $H_0$ against $H_1$ are the quotient of their probabilities.

**Definition (Bayes factor).** If $\pi_0$ and $\pi_1$ are positive, the **Bayes factor** is the quotient of the posterior odds and the prior odds.

$$
\beta(x) := \frac{\hat\pi_0(x) / \hat\pi_1(x)}{\pi_0 / \pi_1} = \frac{\pi_1}{\pi_0} \cdot \frac{\hat\pi_0(x)}{\hat\pi_1(x)} = \frac{\frac{1}{\pi_0} \int_{\Theta_0} \ell(\theta; x) \ d\Pi(\theta)}{\frac{1}{\pi_1} \int_{\Theta_1} \ell(\theta; x) \ d\Pi(\theta)}
$$

The evidence $m(x)$ cancels. The numerator and the denominator are the **average likelihoods** under $H_0$ and $H_1$, because each integral is divided by the prior probability of its set. This $\beta(x)$ is not the power function of a test.

**Interpretation.** The Bayes factor shows how the data change the odds.

$$
\underbrace{\frac{\hat\pi_0(x)}{\hat\pi_1(x)}}_{\text{posterior odds}} = \beta(x) \cdot \underbrace{\frac{\pi_0}{\pi_1}}_{\text{prior odds}}
$$

- If $\beta(x) \gt 1$, the data favor $H_0$.
- If $\beta(x) \lt 1$, the data favor $H_1$.
- If $\beta(x) \approx 1$, the evidence is **weak**, because the data change the odds very little.

## 22.11 Example of the Bayes Factor (Fair Coin)

We toss a coin $200$ times and get $115$ heads. We want to know if we must reject the hypothesis that the coin is **fair**. The number of heads is $X \sim \text{Bin}(200, q)$, and we observe $x = 115$.

**Step 1. Hypotheses and prior.** $H_0$ is simple, and under $H_1$ the prior of $q$ is uniform.

$$
H_0 : q = \frac{1}{2} \qquad \text{vs} \qquad H_1 : q \sim U[0, 1]
$$

The prior is thus $\Pi = \pi_0 \delta_{1/2} + \pi_1 \lambda$, where $\delta_{1/2}$ is the Dirac measure at $\frac{1}{2}$ and $\lambda$ is the Lebesgue measure on $[0, 1]$. The point $\frac{1}{2}$ has measure $0$ for $\lambda$, so it does not change the integral under $H_1$.

**Step 2. Average likelihood under $H_0$.** There is only one value of $q$.

$$
\frac{\hat\pi_0(x)}{\pi_0} m(x) = P(X = 115 \mid H_0) = \binom{200}{115} \left( \frac{1}{2} \right)^{200} \approx 0.0060
$$

**Step 3. Average likelihood under $H_1$.** With a uniform $q$, all the $201$ possible numbers of heads have the same probability.

$$
\frac{\hat\pi_1(x)}{\pi_1} m(x) = P(X = 115 \mid H_1) = \int_0^1 \binom{200}{115} q^{115} (1 - q)^{85} \ dq = \frac{1}{201} \approx 0.0050
$$

**Step 4. Bayes factor.** It is the quotient of the two averages.

$$
\beta(115) = \frac{\pi_1}{\pi_0} \cdot \frac{\hat\pi_0(115)}{\hat\pi_1(115)} \approx \frac{0.0060}{0.0050} \approx 1.2
$$

The value is near $1$, so the evidence is **weak**. The data do not clearly distinguish between $H_0$ and $H_1$.

## 22.12 Comparison with the Likelihood Ratio Test (Fair Coin)

For the same data, the likelihood ratio uses the maximum for $q \in [0, 1]$. The MLE is $\hat q = \frac{x}{n} = \frac{115}{200} = 0.575$.

$$
\ell(\hat q; x) = \binom{200}{115} \hat q^{115} (1 - \hat q)^{85} \approx 0.057
$$

$$
\Lambda(x) = \frac{\ell(\frac{1}{2}; x)}{\sup_{q \in [0, 1]} \ell(q; x)} \approx \frac{0.0060}{0.057} \approx 0.10
$$

This small ratio favors the **rejection** of $H_0$. By Wilks' theorem, $-2 \log \Lambda(x) \approx 4.52$ is larger than $\chi_{1; 0.05}^2 \approx 3.84$, so the test with asymptotic size $0.05$ rejects $H_0$.

**Why the two methods differ.** They use the same likelihood under $H_0$, but not under $H_1$.

- The **likelihood ratio** uses the **maximum**, $0.057$. It considers only the best fit, so it can favor models with more parameters, which is a risk of **overfitting**.
- The **Bayes factor** uses the **average**, $0.0050$. Most values of $q$ explain the data badly and decrease the average, so it tends to **penalize complex models**. The penalty depends on the prior $\Pi$.

**Akaike information criterion (AIC).** The classical approach also has penalties for complexity. For a model $M_j$ with $k_j$ parameters, likelihood $\ell_j$ and MLE $\hat\theta_j$,

$$
\text{AIC}(M_j) = -2 \log \ell_j(\hat\theta_j; x) + 2 k_j
$$

We select the model with the **smallest** AIC. Equivalently, we maximize the **penalized log-likelihood** $\log \ell_j(\hat\theta_j; x) - k_j$.

## 22.13 Bayesian Rule with Asymmetric Losses

The Bayes factor shows how the data change the odds, but it does not select a hypothesis. For a decision, we also need the **loss** of each error. We use unequal losses (see [21 Hypothesis Testing](21-hipotesis-testing.md)), and the action $j$ is the selection of $H_j$.

$$
L(\theta, j) = c_j (1 - \delta_{ij}) \qquad \text{for } \theta \in \Theta_i, \ i \in \lbrace 0, 1 \rbrace
$$

Here $\delta_{ij}$ is the Kronecker delta, $c_1 \gt 0$ is the loss of a **type I error**, and $c_0 \gt 0$ is the loss of a **type II error**.

**Definition (posterior Bayes risk).** The **posterior Bayes risk** of the action $j$ is its expected loss for the posterior distribution of $\theta$, with the observed sample $x$ fixed.

$$
r(j \mid x) := E[L(\theta, j) \mid X = x]
$$

**Proposition (Bayesian rule with asymmetric losses).** Let $\pi_0$ and $\pi_1$ be positive. The rule that minimizes the posterior Bayes risk selects $H_1$ if and only if

$$
\hat\pi_1(x) \ge \frac{c_1}{c_0 + c_1} \quad \Longleftrightarrow \quad \frac{\hat\pi_1(x)}{\hat\pi_0(x)} \ge \frac{c_1}{c_0} \quad \Longleftrightarrow \quad \beta(x) \le \frac{\pi_1}{\pi_0} \cdot \frac{c_0}{c_1}
$$

and selects $H_0$ if not. A quotient with denominator $0$ is $+\infty$ here.

**Proof.** Each action has a loss only when the other hypothesis is true, so

$$
r(1 \mid x) = c_1 \hat\pi_0(x) \qquad \text{and} \qquad r(0 \mid x) = c_0 \hat\pi_1(x)
$$

The rule selects $H_1$ when $r(1 \mid x) \le r(0 \mid x)$, that is, when $c_1 \hat\pi_0(x) \le c_0 \hat\pi_1(x)$. This is the second condition. The first one follows from $\hat\pi_0(x) = 1 - \hat\pi_1(x)$, and the third one from the definition of $\beta(x)$. If the two risks are equal, the two actions are optimal, and the rule selects $H_1$ by convention. $\blacksquare$

**Interpretation.**

- **Equal losses.** If $c_0 = c_1$, the rule selects $H_1$ when $\hat\pi_1(x) \ge \frac{1}{2}$, so it selects the **more probable** hypothesis.
- **Worse type I error.** If $c_1$ increases, the threshold for $\hat\pi_1(x)$ increases, and we need **stronger evidence** to reject $H_0$.
- **Worse type II error.** If $c_0$ increases, the threshold decreases, and we reject $H_0$ more easily.

The threshold for $\beta(x)$ depends on the losses and on the **prior odds**. The rule does not fix a significance level $\alpha$.

## 22.14 Example of a Bayesian Test (Normal Mean)

Let $X_1, X_2, \dots, X_n$ be i.i.d. with distribution $N(\mu, \sigma^2)$, where $\sigma^2$ is **known**. We consider the **one-sided test**

$$
H_0 : \mu \le \mu_0 \qquad \text{vs} \qquad H_1 : \mu \gt \mu_0
$$

**Step 1. Prior and posterior.** We use the conjugate prior $\mu \sim N(\xi, \tau^2)$. The posterior is also normal (see [20 Point Estimation Techniques](20-point-estimation-techniques.md)).

$$
\mu \mid X = x \ \sim \ N\left( \mu_\star(x), \sigma_\star^2 \right)
$$

$$
\mu_\star(x) = \frac{\sigma^2}{n \tau^2 + \sigma^2} \xi + \frac{n \tau^2}{n \tau^2 + \sigma^2} \bar x_n \qquad \text{and} \qquad \sigma_\star^2 = \frac{\tau^2 \sigma^2}{n \tau^2 + \sigma^2}
$$

Here $\mu_0$ is the limit between the two hypotheses, and not the mean of the prior, which is $\xi$.

**Step 2. Posterior probability of $H_0$.** We standardize $\mu$ with its posterior mean and variance, and $\Phi$ is the distribution function of $N(0, 1)$.

$$
\hat\pi_0(x) = P(\mu \le \mu_0 \mid X = x) = \Phi\left( \frac{\mu_0 - \mu_\star(x)}{\sigma_\star} \right)
$$

With $\hat\pi_1(x) = 1 - \hat\pi_0(x)$, the rule of section 22.13 gives the decision.

**Step 3. Noninformative limit.** If $\tau \to \infty$, the prior becomes flat and has no preference for any value of $\mu$. The limit corresponds to the **improper prior** $\pi(\mu) \propto 1$. The weight of $\xi$ converges to $0$, so $\mu_\star(x) \to \bar x_n$ and $\sigma_\star^2 \to \sigma^2 / n$. Since $\Phi$ is continuous,

$$
\hat\pi_0(x) \to \Phi\left( \frac{\mu_0 - \bar x_n}{\sigma / \sqrt{n}} \right)
$$

**This limit is the classical one-sided p-value.** The test with level $\alpha$ rejects $H_0$ if $\bar x_n \gt \mu_0 + z_\alpha \frac{\sigma}{\sqrt{n}}$, because its size is the power at the boundary $\mu = \mu_0$. Its p-value is thus (see [21 Hypothesis Testing](21-hipotesis-testing.md))

$$
\hat\alpha(x) = P_{\mu_0}(\bar X_n \ge \bar x_n) = 1 - \Phi\left( \frac{\bar x_n - \mu_0}{\sigma / \sqrt{n}} \right) = \Phi\left( \frac{\mu_0 - \bar x_n}{\sigma / \sqrt{n}} \right)
$$

The last equality is the symmetry of the normal distribution, $1 - \Phi(z) = \Phi(-z)$.

**Why the two values are equal.** The two methods use the same distance between $\bar x_n$ and $\mu_0$, with the same variance $\sigma^2 / n$, but the random quantity is different.

- **p-value.** The parameter is fixed at $\mu_0$, and $\bar X_n \sim N(\mu_0, \sigma^2 / n)$ is random. It is the probability that $\bar X_n \ge \bar x_n$.
- **Posterior probability.** The sample is fixed at $\bar x_n$, and $\mu \sim N(\bar x_n, \sigma^2 / n)$ is random. It is the probability that $\mu \le \mu_0$.

> [!WARNING]
> **The equality is not general**
>
> The p-value is equal to the posterior probability of $H_0$ here because the population is normal, the test is one-sided, and the prior is flat. In general, the p-value is not the probability that $H_0$ is true.

## 22.15 Jeffreys Scale

The **Jeffreys scale** is a practical rule to describe in words how strong the evidence of a Bayes factor is. In this note, $\beta(x)$ has $H_0$ in the numerator, so a **large** value favors $H_0$ and a **small** value favors $H_1$.

| Evidence | $\beta(x)$ if it favors $H_0$ | $\beta(x)$ if it favors $H_1$ | Absolute value of $\log_{10} \beta(x)$ |
| --- | --- | --- | --- |
| Not worth more than a mention | $1$ to $10^{1/2}$ | $10^{-1/2}$ to $1$ | $0$ to $0.5$ |
| Substantial | $10^{1/2}$ to $10$ | $10^{-1}$ to $10^{-1/2}$ | $0.5$ to $1$ |
| Strong | $10$ to $10^{3/2}$ | $10^{-3/2}$ to $10^{-1}$ | $1$ to $1.5$ |
| Very strong | $10^{3/2}$ to $10^2$ | $10^{-2}$ to $10^{-3/2}$ | $1.5$ to $2$ |
| **Decisive** | More than $10^2$ | Less than $10^{-2}$ | More than $2$ |

The scale is **heuristic**. Its limits are a convention and do not come from a theorem.

- **Symmetry.** If we exchange the two hypotheses, the Bayes factor becomes $\beta(x)^{-1}$, and the scale is the same. In **classical tests** there is **asymmetry**, because we presume that $H_0$ is true (see [21 Hypothesis Testing](21-hipotesis-testing.md)).
- **Logarithm.** It is usual to report $\log_{10} \beta(x)$. Its sign shows the favored hypothesis, positive for $H_0$ and negative for $H_1$, and its absolute value shows the strength of the evidence.

For the coin of section 22.11, $\log_{10} 1.2 \approx 0.08$, so the evidence for $H_0$ is not worth more than a mention.

> [!NOTE]
> **The inverse definition is also frequent**
>
> Some texts define the Bayes factor with $H_1$ in the numerator, which is $\beta(x)^{-1}$ in this note. Large values then favor $H_1$, so we must know the definition before we read the scale.

## 22.16 Graphical Interpretation of the Bayesian Test

The rule of section 22.13 compares the Bayes factor with a **decision threshold**.

$$
\kappa := \frac{\pi_1}{\pi_0} \cdot \frac{c_0}{c_1}
$$

The logarithm is increasing, so we can compare the logarithms. We select $H_1$ if $\log_{10} \beta(x) \le \log_{10} \kappa$, and $H_0$ if not.

![Axis of the base-10 logarithm of the Bayes factor from −3 to 3, with a bar that changes from orange, which is evidence for H1, through gray at 0 to purple, which is evidence for H0. The threshold log κ = 0.5 divides the axis into the region to the left, where we select H1, and the region to the right, where we select H0](Attachments/bayesian-test-threshold.svg)

- **Color.** It shows the evidence of the **data**, orange for $H_1$ and purple for $H_0$. It is neutral at $0$, where $\beta(x) = 1$.
- **Threshold.** It shows the effect of the **prior odds** and of the **losses**. If $\pi_0 = \pi_1$ and $c_0 = c_1$, then $\kappa = 1$ and the threshold is at $0$.

In the figure, $\log_{10} \kappa = 0.5$. Between $0$ and $0.5$, the data weakly favor $H_0$, but we select $H_1$, because $H_1$ has a larger prior probability or a type II error is worse. The evidence and the decision are thus **different** things.

## 22.17 Credible Regions

The Bayesian approach also has an equivalent of the confidence region. It uses the posterior distribution of $\theta$ for the observed sample $x$, and we assume that this distribution has a density $p_x(\theta)$ on $\Theta$.

**Definition (credible region).** A **credible region** for $\theta$ with level $1 - \alpha$ is a set $C(x) \in \mathcal B_\Theta$, where $\mathcal B_\Theta$ is the Borel $\sigma$-algebra on $\Theta$, such that

$$
P(\theta \in C(x) \mid X = x) = \int_{C(x)} p_x(\theta) \ d\theta \ge 1 - \alpha
$$

Here $x$ is fixed and $\theta$ is random, which is the opposite of a confidence region. Section 22.21 compares the two regions.

## 22.18 Highest Posterior Density Region

Many sets satisfy the definition of a credible region, and $\Theta$ is always one of them. We want a region that is as **small** as possible, so we keep only the values of $\theta$ with the highest posterior density.

**Definition (HPD region).** The **highest posterior density (HPD) region** with level $1 - \alpha$ is

$$
C(x) = \lbrace \theta \in \Theta \mid p_x(\theta) \ge c_\alpha \rbrace
$$

where $c_\alpha$ is the **largest** constant such that

$$
\int_{C(x)} p_x(\theta) \ d\theta \ge 1 - \alpha
$$

A smaller constant also satisfies the inequality, but it gives a region that is larger than necessary.

**Properties.**

- **Most probable values.** Each value in the region has a higher posterior density than each value outside it. If the MAP estimator exists, it is thus in the region (see [20 Point Estimation Techniques](20-point-estimation-techniques.md)).
- **Minimum size.** If the integral is exactly $1 - \alpha$, no other credible region with level $1 - \alpha$ is smaller (see section 22.19).
- **Form.** The region is not always an interval. If the posterior density has two separate peaks, the region can be the union of two intervals.

## 22.19 Exact Level and Minimum Length

**Exact level.** A posterior distribution with a density has a continuous distribution function. We can thus select a credible region with probability **exactly** $1 - \alpha$, as for confidence intervals. For the HPD region, this is also true if the set of the $\theta$ with $p_x(\theta) = c_\alpha$ has measure $0$. If the density has a flat part at the height $c_\alpha$, the region contains all of it, so its probability can be larger than $1 - \alpha$.

**Proposition (minimum size).** Let $\lambda$ be the Lebesgue measure, which is the length in one dimension. If the HPD region $C$ has probability exactly $1 - \alpha$, then $\lambda(C) \le \lambda(D)$ for every credible region $D$ with level $1 - \alpha$.

**Proof.** The probability of $D$ is at least that of $C$. We remove the common part $C \cap D$ from the two sets, so

$$
\int_{C \setminus D} p_x(\theta) \ d\theta \le \int_{D \setminus C} p_x(\theta) \ d\theta
$$

The density is at least $c_\alpha$ in $C$ and smaller than $c_\alpha$ outside it. Thus

$$
c_\alpha \lambda(C \setminus D) \le \int_{C \setminus D} p_x(\theta) \ d\theta \le \int_{D \setminus C} p_x(\theta) \ d\theta \le c_\alpha \lambda(D \setminus C)
$$

Since $c_\alpha \gt 0$, we get $\lambda(C \setminus D) \le \lambda(D \setminus C)$. We add $\lambda(C \cap D)$ to the two sides, and the result is $\lambda(C) \le \lambda(D)$. $\blacksquare$

**Unimodal posterior.** If $\theta$ is one-dimensional and the posterior density has only one peak, it increases before the peak and decreases after it. The values with $p_x(\theta) \ge c_\alpha$ then form an interval, so the HPD region is the **interval of minimum length** with level $1 - \alpha$.

## 22.20 HPD Region with a Noninformative Prior

With the noninformative prior $\pi(\theta) \propto 1$, the posterior density is proportional to the likelihood, if the integral of the likelihood is finite.

$$
p_x(\theta) = \frac{\ell(\theta; x)}{\int_\Theta \ell(t; x) \ dt}
$$

The denominator does not depend on $\theta$, so we can include it in the constant. The HPD region then contains the values of $\theta$ with the **highest likelihood**.

$$
C(x) = \lbrace \theta \in \Theta \mid \ell(\theta; x) \ge c_\alpha' \rbrace \qquad \text{with} \qquad c_\alpha' := c_\alpha \int_\Theta \ell(t; x) \ dt
$$

**Relation with the likelihood ratio test.** The likelihood ratio test of $H_0 : \theta = \theta_0$ accepts $H_0$ if $\Lambda(x) \ge k$ (see [21 Hypothesis Testing](21-hipotesis-testing.md)). If $k$ is the same for every $\theta_0$, the theorem of section 22.2 gives the confidence region

$$
\left\lbrace \theta \in \Theta \mid \ell(\theta; x) \ge k \ \sup_{t \in \Theta} \ell(t; x) \right\rbrace
$$

The two regions have the same **form**, but we select the constants differently. For $c_\alpha'$ we use the posterior probability, and for $k$ we use the significance level of the test.

For the mean of a normal population with known variance, the two regions are equal to the classical confidence interval. Section 22.22 finds the HPD region, and the likelihood ratio test of $H_0 : \mu = \mu_0$ gives the same interval, because $-2 \log \Lambda(x) = n (\bar x_n - \mu_0)^2 / \sigma^2$ depends only on the distance between $\bar x_n$ and $\mu_0$. In other models, the two regions are frequently equal or similar, but not always.

## 22.21 Comparison of Credible and Confidence Regions

The conditions of the two regions have a similar form, but their meaning is different.

| Aspect | Credible region (Bayesian) | Confidence region (classical) |
| --- | --- | --- |
| **Random quantity** | $\theta$ is random and $x$ is fixed | $X$ is random and $\theta$ is fixed |
| **Probability measure** | Posterior distribution of $\theta$ given $x$ | Distribution of $X$ for the parameter $\theta$ |
| **Condition** | $P(\theta \in C(x) \mid X = x) \ge 1 - \alpha$ | $P_\theta(\theta \in C(X)) \ge 1 - \alpha$ for every $\theta \in \Theta$ |
| **Meaning of the level** | Posterior credibility of the observed region | Long-run coverage of the method |
| **Interpretation of probability** | Bayesian, a degree of belief | Frequentist or physical, a relative frequency in the long run |

- **Credible region.** After the data, we can say that $\theta$ is in the observed region $C(x)$ with probability at least $1 - \alpha$. This probability depends on the **prior**.
- **Confidence region.** The level describes the **method**, for all the possible samples. After the data, the observed region contains $\theta$ or it does not, so we do not assign a probability to it (see [18 Confidence Intervals](18-confidence-intervals.md)). This approach does not need a prior.

## 22.22 Example of a Credible Interval (Normal Mean)

We use the model of section 22.14, which is a sample of size $n$ from $N(\mu, \sigma^2)$ with **known** $\sigma^2$ and the conjugate prior $\mu \sim N(\xi, \tau^2)$. The posterior is $N(\mu_\star(x), \sigma_\star^2)$, and we write $\mu_\star$ for $\mu_\star(x)$.

**Step 1. HPD region.** We multiply the condition $p_x(\mu) \ge c_\alpha$ by $\sqrt{2\pi} \ \sigma_\star$.

$$
C(x) = \left\lbrace \mu \in \mathbb R \mid e^{-(\mu - \mu_\star)^2 / (2 \sigma_\star^2)} \ge c_\alpha \sqrt{2\pi} \ \sigma_\star \right\rbrace
$$

**Step 2. Form of the region.** The exponential decreases when the distance $|\mu - \mu_\star|$ increases. The condition is thus $|\mu - \mu_\star| \le r$ for some $r \gt 0$, and the region is an interval with center $\mu_\star$.

**Step 3. Limits.** We select $r$ such that the posterior probability is exactly $1 - \alpha$. Under the posterior, $(\mu - \mu_\star) / \sigma_\star \sim N(0, 1)$, so $r = z_{\alpha/2} \ \sigma_\star$.

$$
C(x) = \left[ \mu_\star - z_{\alpha/2} \ \sigma_\star, \ \mu_\star + z_{\alpha/2} \ \sigma_\star \right]
$$

**Step 4. Noninformative limit.** If $\tau \to \infty$, then $\mu_\star \to \bar x_n$ and $\sigma_\star^2 \to \sigma^2 / n$. For the improper prior $\pi(\mu) \propto 1$, the region is

$$
C(x) = \left[ \bar x_n - z_{\alpha/2} \frac{\sigma}{\sqrt{n}}, \ \bar x_n + z_{\alpha/2} \frac{\sigma}{\sqrt{n}} \right]
$$

This is the **classical confidence interval** with level $1 - \alpha$ (see [18 Confidence Intervals](18-confidence-intervals.md)).

**Effect of the prior.** For a finite $\tau$, the center moves from $\bar x_n$ toward the prior mean $\xi$. The interval is also **shorter** than the classical one, because $\sigma_\star^2 \lt \sigma^2 / n$.

> [!WARNING]
> **Equal intervals, different interpretations**
>
> In the noninformative limit, the two intervals have the same limits, but $1 - \alpha$ is a **posterior probability** for the credible interval and a frequentist **coverage** for the confidence interval.