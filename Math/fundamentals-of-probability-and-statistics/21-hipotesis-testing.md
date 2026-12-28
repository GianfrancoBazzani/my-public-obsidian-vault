# 21 Hypothesis Testing

**Hypothesis testing** uses a sample to decide if we reject a statement about the population, which is the **null hypothesis** $H_0$. This note formulates a test as a decision problem (21.1 to 21.8), shows how to measure and compare tests (21.9 to 21.12), finds the best test with the Neyman-Pearson lemma (21.13 to 21.16), defines the p-value (21.17 and 21.18), and introduces the likelihood ratio test and its asymptotic distribution (21.19 to 21.24).

## 21.1 Hypothesis Testing as a Decision Problem

**Example (mean weight of a population).** We take a sample to decide if the mean weight $\mu$ of a population is equal to a value $\mu_0$, which can be a target, a past value, or an expected value. The null hypothesis is $H_0: \mu = \mu_0$, and the decision is **binary**.

- **Do not reject** $H_0$. The study continues with $\mu = \mu_0$, but this does not prove that $H_0$ is true. It is an error if $H_0$ is **false**.
- **Reject** $H_0$. We change the parameter of the study, and we do this only with **sufficient evidence** against $H_0$. It is an error if $H_0$ is **true**.

We want the action that minimizes some notion of **loss** associated with these two errors. The natural framework for this is **statistical decision theory**.

## 21.2 Parametric and Nonparametric Cases

**Parametric case.** In the classical approach, a **finite-dimensional** parameter vector $\theta$ indexes the family of distributions (see [15 Introduction to Statistical Inference](15-introduction-to-statistic-inference.md)). We can write the family with the **probability measure** $P$ or with the **distribution function** $F$.

$$
\lbrace P_\theta \mid \theta \in \Theta \rbrace \qquad \text{or} \qquad \lbrace F_\theta \mid \theta \in \Theta \rbrace
$$

**Nonparametric case.** This case is more general, because there is no finite-dimensional $\theta$. The **statistical model** is a class $\mathcal{P}$ that can contain **any** probability distribution on the sample space $\mathcal{X}$. Equivalently, it is a class $\mathcal{F}$ of distribution functions.

$$
\mathcal{P} \subseteq \lbrace P \mid P \text{ is a probability distribution on } \mathcal{X} \rbrace
$$

$$
\mathcal{F} \subseteq \lbrace F \mid F \text{ is a distribution function on } \mathcal{X} \rbrace
$$

**Notation.** The joint distribution of a simple random sample is the product of the distributions of its $n$ observations. We use the same letter for one observation and for the sample, and the argument shows which one we mean.

$$
P \equiv P^{\otimes n} = \bigotimes_{i=1}^{n} P \qquad \text{and} \qquad F(x) \equiv F^{(n)}(x_1, \dots, x_n) = \prod_{i=1}^{n} F(x_i)
$$

## 21.3 Decision Rule, Loss, and Risk

These definitions generalize the loss and the risk of a point estimator (see [19 Point Estimators](19-point-estimators.md)). The distribution $P$ replaces the parameter $\theta$, and the action $a$ replaces the estimate $\hat\theta$.

**Definition (decision rule).** Let $\mathcal{X}$ be the sample space, and let the **action space** $\mathcal{A}$ be the set of all possible actions. A **decision rule** is a measurable function

$$
T : \mathcal{X} \to \mathcal{A}
$$

Technically, $(\mathcal{X}, \Sigma_{\mathcal{X}})$ and $(\mathcal{A}, \Sigma_{\mathcal{A}})$ are measurable spaces, where $\Sigma_{\mathcal{X}}$ and $\Sigma_{\mathcal{A}}$ are the σ-algebras.

**Definition (loss function).** A **loss function** is a function

$$
L : \mathcal{P} \times \mathcal{A} \to [0, \infty)
$$

such that $a \mapsto L(P, a)$ is measurable for every $P \in \mathcal{P}$. The value $L(P, a)$ is the loss of the action $a$ when the true distribution is $P$.

**Definition (risk).** The **risk** of a decision rule $T$ is its expected loss, as a function of $P$.

$$
R_T(P) = E_P[L(P, T(X))]
$$

**Two particular cases.**

- **Point estimation.** The actions are values of the parameter, $\mathcal{A} \subseteq \Theta$, and $T(X)$ is the estimate.
- **Hypothesis test.** The action space is $\mathcal{A} = \lbrace 0, 1 \rbrace$, where $1$ means to reject $H_0$ and $0$ means not to reject it. The rule is also written $\varphi(X)$.

## 21.4 Null and Alternative Hypotheses

We divide the statistical model $\mathcal{P}$ into two disjoint classes, $\mathcal{P}_0$ and $\mathcal{P}_1$. Each hypothesis states which class contains the true distribution $P$.

- The **null hypothesis** $H_0$ states that $P \in \mathcal{P}_0$.
- The **alternative hypothesis** $H_1$ states that $P \in \mathcal{P}_1$.

**Definition (nonrandomized test).** A **test** is a decision rule $T : \mathcal{X} \to \lbrace 0, 1 \rbrace$. It has only two values, so it is always the indicator function of a set $C \in \Sigma_{\mathcal{X}}$.

$$
T(X) = \mathbf 1_C(X) = \begin{cases}
1 & \text{if } X \in C \quad \text{(reject } H_0 \text{)} \\
0 & \text{if } X \notin C \quad \text{(do not reject } H_0 \text{)}
\end{cases}
$$

The set $C$ is the **rejection region**, or **critical region**. To select a test is thus to select $C$.

The action $0$ is often called to **accept** $H_0$, but it only means not to reject it.

**Types of error.** The two errors of section 21.1 have names.

| | $H_0$ is true, $P \in \mathcal{P}_0$ | $H_0$ is false, $P \in \mathcal{P}_1$ |
|---|---|---|
| **Reject** $H_0$, $T(X) = 1$ | **Type I error** | Correct |
| **Do not reject** $H_0$, $T(X) = 0$ | Correct | **Type II error** |

## 21.5 Risk for the 0-1 Loss

**Definition (0-1 loss).** The **0-1 loss** is $0$ if the decision is correct and $1$ if it is incorrect. For $P \in \mathcal{P}_i$ and the action $j$, with $i, j \in \lbrace 0, 1 \rbrace$,

$$
L(P, j) = 1 - \delta_{ij}
$$

where $\delta_{ij}$ is the **Kronecker delta**, which is $1$ if $i = j$ and $0$ if $i \neq j$.

**Risk.** The expected value of a loss that is only $0$ or $1$ is the probability that it is $1$. The risk is thus the **probability of an error**, of type I if $P \in \mathcal{P}_0$ and of type II if $P \in \mathcal{P}_1$.

$$
R_T(P) = \begin{cases}
P(\lbrace x \mid T(x) = 1 \rbrace) = P(C) & \text{if } P \in \mathcal{P}_0 \\
P(\lbrace x \mid T(x) = 0 \rbrace) = P(C^c) & \text{if } P \in \mathcal{P}_1
\end{cases}
$$

With indicator functions, this is one formula.

$$
R_T(P) = P(C) \ \mathbf 1_{\mathcal{P}_0}(P) + P(C^c) \ \mathbf 1_{\mathcal{P}_1}(P)
$$

**Unequal losses.** The 0-1 loss gives the **same loss** to the two types of error. If one error is worse than the other, we use a constant $c_j \ge 0$ for each action, where $c_1$ is the loss of a type I error and $c_0$ is the loss of a type II error.

$$
L(P, j) = c_j (1 - \delta_{ij}) \qquad \text{for } P \in \mathcal{P}_i
$$

## 21.6 Randomized Decision Rules

A nonrandomized rule gives one action $T(x)$ for each sample $x$. A randomized rule selects the action **at random**, with probabilities that depend on $x$. Section 21.15 shows a case in which this is useful.

**Definition (randomized decision rule).** A **randomized decision rule** is a function $\delta : \mathcal{X} \times \Sigma_{\mathcal{A}} \to [0, 1]$ with two properties.

- For every $A \in \Sigma_{\mathcal{A}}$, $\delta(\cdot, A)$ is a **measurable function**.
- For every $x \in \mathcal{X}$, $\delta(x, \cdot)$ is a **probability measure** on $(\mathcal{A}, \Sigma_{\mathcal{A}})$.

The value $\delta(x, A)$ is the probability that the selected action is in $A$ when the sample is $x$. This $\delta$ is not the Kronecker delta of section 21.5.

**Example (discrete rules).** Let $T_0, T_1, \dots, T_n$ be nonrandomized decision rules, and let $p_0, p_1, \dots, p_n$ be non-negative measurable functions such that

$$
\sum_{j=0}^{n} p_j(x) = 1 \qquad \text{for every } x \in \mathcal{X}
$$

The rule that selects the action $T_j(x)$ with probability $p_j(x)$ adds the probabilities of the rules whose action is in $A$.

$$
\delta(x, A) = \sum_{j=0}^{n} \mathbf 1_A(T_j(x)) \ p_j(x) \qquad \text{for every } x \in \mathcal{X} \text{ and } A \in \Sigma_{\mathcal{A}}
$$

Equivalently, $\delta(x, \cdot)$ is a weighted sum of **Dirac measures**, where $\delta_a^{\text{Dirac}}$ gives probability $1$ to the action $a$.

$$
\delta(x, \cdot) = \sum_{j=0}^{n} p_j(x) \ \delta_{T_j(x)}^{\text{Dirac}}
$$

**Nonrandomized rules** are a particular case. If $p_j(x) = 1$ for one $j$ and every $x \in \mathcal{X}$, the rule is $T_j$.

## 21.7 Loss and Risk of Randomized Rules

For a fixed sample $x$, a randomized rule can select different actions, so we average their losses.

**Definition (loss function for randomized rules).** The **loss** of a randomized rule $\delta$ for the sample $x$ is

$$
L(P, \delta, x) := \int_{\mathcal{A}} L(P, a) \ d\delta(x, a)
$$

If $\delta$ is a nonrandomized rule $T$, all the probability is at the action $T(x)$, and the integral is the loss $L(P, T(x))$ of section 21.3.

**Risk.** As in section 21.3, the risk is the expected loss over all the possible samples.

$$
R_\delta(P) = E_P[L(P, \delta, X)]
$$

## 21.8 Randomized Tests

**Definition (randomized test).** A **randomized test** is a randomized decision rule $\delta$ with $\mathcal{A} = \lbrace 0, 1 \rbrace$. For every $x \in \mathcal{X}$,

$$
\varphi(x) := \delta(x, \lbrace 1 \rbrace) = p_1(x) \in [0, 1] \qquad \text{and} \qquad 1 - \varphi(x) = \delta(x, \lbrace 0 \rbrace) = p_0(x)
$$

The value $\varphi(x)$ is the **probability to reject** $H_0$ when the observed sample is $x$. There are only two actions, so the function $\varphi$ defines the full test.

A nonrandomized test is the particular case in which $\varphi(x)$ is only $0$ or $1$, that is, $\varphi = \mathbf 1_C$.

## 21.9 Power Function and Size of a Test

**Definition (power function).** The **power function** of a test $\varphi$, randomized or not, is the **probability to reject** $H_0$ when the true distribution is $P \in \mathcal{P}$.

$$
\beta(P) := E_P[\varphi(X)]
$$

For a nonrandomized test, $\beta(P) = P(C)$. Its meaning depends on which hypothesis is true.

- If $P \in \mathcal{P}_0$, $\beta(P)$ is the probability of a **type I error**, so we want it to be small.
- If $P \in \mathcal{P}_1$, $\beta(P)$ is the probability of a correct rejection, so we want it to be large. The probability of a **type II error** is $1 - \beta(P)$.

With the 0-1 loss, the risk is thus $\beta(P)$ under $H_0$ and $1 - \beta(P)$ under $H_1$.

**Definition (size and significance level).** The **size** of a test is the supremum of its power function under $H_0$.

$$
\sup_{P \in \mathcal{P}_0} \beta(P)
$$

A test has **significance level** $\alpha \in (0, 1)$ if its size is less than or equal to $\alpha$.

The level is thus an **upper bound** for the probability of a type I error, for every $P \in \mathcal{P}_0$. A test with size $0.03$ has level $0.05$, and also level $0.03$.

## 21.10 Example of Power (One-Sided Test for a Normal Mean)

Let $X_1, X_2, \dots, X_n$ be i.i.d. with distribution $N(\mu, \sigma^2)$, where $\sigma^2$ is **known** and $\mu \in \mathbb{R}$. We consider the **one-sided test**

$$
H_0 : \mu \le \mu_0 \qquad \text{vs} \qquad H_1 : \mu \gt \mu_0
$$

A large sample mean is evidence against $H_0$, so we reject $H_0$ if $\bar{X}_n$ is larger than a threshold $c \in \mathbb{R}$.

$$
T_c(X) = \mathbf 1_{\lbrace \bar{X}_n \gt c \rbrace}
$$

**Power function.** The sample mean has distribution $N(\mu, \sigma^2 / n)$ (see [16 Sampling Distributions of the Mean and Variance](16-mean-and-variance-sample-distributions.md)). We standardize it, and $\Phi$ is the distribution function of $N(0, 1)$.

$$
\beta_{T_c}(\mu) = P_\mu(\bar{X}_n \gt c) = P_\mu\left( \frac{\sqrt{n} (\bar{X}_n - \mu)}{\sigma} \gt \frac{\sqrt{n} (c - \mu)}{\sigma} \right) = 1 - \Phi\left( \frac{\sqrt{n} (c - \mu)}{\sigma} \right)
$$

**Size.** The power $\beta_{T_c}(\mu)$ is an **increasing** function of $\mu$, because $c - \mu$ decreases. Its supremum under $H_0$ is thus at the boundary $\mu = \mu_0$.

$$
\sup_{\mu \le \mu_0} \beta_{T_c}(\mu) = \beta_{T_c}(\mu_0) = 1 - \Phi\left( \frac{\sqrt{n} (c - \mu_0)}{\sigma} \right)
$$

## 21.11 Comparison of Tests with Level α

The best test would have the minimum risk for **every** $P \in \mathcal{P}$, but such a test does not always exist. In section 21.10, with the 0-1 loss, a larger threshold $c$ decreases the risk under $H_0$ and increases it under $H_1$, so no $T_c$ is the best for every $\mu$.

As with estimators, there are usually many **admissible** tests, which are those to which no other test is preferable (see [19 Point Estimators](19-point-estimators.md)). An alternative is to fix a significance level $\alpha$ and to give the worst value to each test that does not respect it.

**Definition (extended risk).** Let $T$ be a test and $\alpha \in (0, 1)$. The **extended risk** of $T$ is

$$
r_T^\alpha := \begin{cases}
+\infty & \text{if } \sup_{P \in \mathcal{P}_0} R_T(P) \gt \alpha \\
r^1[R_T \vert _{\mathcal{P}_1}] & \text{if not}
\end{cases}
$$

Here $r^1[R_T \vert _{\mathcal{P}_1}]$ is a number that summarizes the risk function restricted to $\mathcal{P}_1$, and we assume that it is **finite**. For example, the **minimax** criterion uses the largest risk under $H_1$.

$$
r^1[R_T \vert _{\mathcal{P}_1}] = \sup _{P \in \mathcal{P}_1} R_T(P)
$$

**Total preorder of level $\alpha$.** The extended risk is one value in $\mathbb{R} \cup \lbrace +\infty \rbrace$ for each test, so all the tests are comparable.

$$
T_1 \gtrsim^\alpha T_2 \quad \Longleftrightarrow \quad r_{T_1}^\alpha \le r_{T_2}^\alpha
$$

- A test that respects the level is always better than a test that does not, because its extended risk is finite.
- Between two tests that respect the level, the better one has the smaller summary $r^1$ of the risk under $H_1$.

**Presumption of innocence.** With the 0-1 loss, a probability of a type I error larger than $\alpha$ is **unacceptable**. We presume that $H_0$ is true, as a court presumes that a person is innocent, and we need strong evidence to reject it. The two hypotheses thus do not have the same role.

## 21.12 Uniformly Most Powerful Tests

We now compare only the tests that respect the level, which are those in the class

$$
\mathcal{T}^\alpha := \left\lbrace T \mid \sup_{P \in \mathcal{P}_0} R_T(P) \le \alpha \right\rbrace = \lbrace T \mid r_T^\alpha \lt \infty \rbrace
$$

With the 0-1 loss, $R_T(P) = \beta_T(P)$ for $P \in \mathcal{P}_0$, so $\mathcal{T}^\alpha$ is the class of the tests with **significance level** $\alpha$.

**Definition (UMP test).** A test $T^\star \in \mathcal{T}^\alpha$ is **uniformly most powerful (UMP) of level $\alpha$** if

$$
\beta_{T^\star}(P) \ge \beta_T(P) \qquad \text{for every } P \in \mathcal{P}_1 \text{ and } T \in \mathcal{T}^\alpha
$$

Under $H_1$, the risk is $R_T(P) = 1 - \beta_T(P)$, so an equivalent condition is $R_{T^\star}(P) \le R_T(P)$. The word **uniformly** means that the same test $T^\star$ has the largest power for every $P \in \mathcal{P}_1$.

**UMP tests as maxima.** The risk function also defines a **partial preorder**, in which some tests are not comparable.

$$
T \gtrsim T' \quad \Longleftrightarrow \quad R_T(P) \le R_{T'}(P) \quad \text{for every } P \in \mathcal{P}
$$

We keep the class $\mathcal{T}^\alpha$ of the tests with significance level $\alpha$, but we compare them with the unequal losses of section 21.5, where $c_1 = 0 \lt c_0$. A type I error then has no loss, because the level already limits it.

$$
R_T(P) = \begin{cases}
0 & \text{if } P \in \mathcal{P}_0 \\
c_0 (1 - \beta_T(P)) & \text{if } P \in \mathcal{P}_1
\end{cases}
$$

Only the power under $H_1$ is now important, so the UMP tests are exactly the **maxima** of $\mathcal{T}^\alpha$ for $\gtrsim$.

## 21.13 Systematic Search for UMP Tests

The test $T_c$ of section 21.10 comes from **intuition**. It is reasonable, but we did not prove that it is the best one, and we could use a different statistic, such as the **sample median** or **Student's t statistic**.

The **Neyman-Pearson lemma** confirms that the test with the sample mean is the **optimal** one for this problem (section 21.16). More importantly, it gives a **systematic method** to find the most powerful test of a **simple** hypothesis versus a **simple** hypothesis.

A hypothesis is **simple** if its class contains only one distribution, such as $\mu = \mu_0$ with known $\sigma^2$. The hypothesis $\mu \le \mu_0$ is not simple.

## 21.14 Neyman-Pearson Lemma (Nonrandomized Tests)

**Theorem (Neyman-Pearson lemma).** Let $X = (X_1, X_2, \dots, X_n)$ be a random sample with distribution $P_\theta$, and let $f_\theta(x)$ be its density function or its probability function, with $x = (x_1, x_2, \dots, x_n)$. Let $C^\ast \subseteq \mathcal{X}$ be a set such that, for some constant $k \gt 0$,

$$
C_R := \lbrace x \in \mathcal{X} \mid f_{\theta_1}(x) \gt k f_{\theta_0}(x) \rbrace \subseteq C^\ast \subseteq \lbrace x \in \mathcal{X} \mid f_{\theta_1}(x) \ge k f_{\theta_0}(x) \rbrace
$$

If $P_{\theta_0}(C^\ast) = \alpha$, then $C^\ast$ is the critical region of a **most powerful** test with significance level $\alpha$ for

$$
H_0 : \theta = \theta_0 \qquad \text{vs} \qquad H_1 : \theta = \theta_1
$$

## 21.15 Interpretation of the Neyman-Pearson Lemma

For an observed $x$, $f_{\theta_0}(x)$ and $f_{\theta_1}(x)$ are the likelihoods of the two values of $\theta$ (see [20 Point Estimation Techniques](20-point-estimation-techniques.md)). The optimal test uses their quotient, the **likelihood ratio**.

$$
\frac{f_{\theta_1}(x)}{f_{\theta_0}(x)}
$$

- **Decision.** We reject $H_0$ if the ratio is larger than $k$. A larger ratio is stronger evidence for $H_1$ against $H_0$.
- **Threshold.** We select $k$ to get exactly the level $\alpha$. If $k$ increases, $C_R$ becomes smaller or stays the same, so a smaller $\alpha$ usually needs a larger $k$.
- **Boundary.** In $C_R$ we always reject $H_0$. The region $C^\ast$ can also include samples whose ratio is equal to $k$, to get the exact level.

**When the lemma does not apply.** The lemma needs a $k \gt 0$ and a region $C^\ast$ with $P_{\theta_0}(C^\ast) = \alpha$. A value of $k$ is not useful in these cases.

- The largest region is too small, $P_{\theta_0}(C^\ast) \le P_{\theta_0}(f_{\theta_1} \ge k f_{\theta_0}) \lt \alpha$.
- The smallest region is too large, $P_{\theta_0}(C^\ast) \ge P_{\theta_0}(f_{\theta_1} \gt k f_{\theta_0}) \gt \alpha$.
- The level $\alpha$ is between these two probabilities, but no region $C^\ast$ has exactly this probability. This is frequent for **discrete** distributions.

If no $k \gt 0$ is useful, the lemma does not apply.

**Randomized version.** In this situation we can use a randomized test (section 21.8), which rejects $H_0$ with probability $\gamma \in [0, 1]$ at the boundary.

$$
\varphi(x) = \begin{cases}
1 & \text{if } f_{\theta_1}(x) \gt k f_{\theta_0}(x) \\
\gamma & \text{if } f_{\theta_1}(x) = k f_{\theta_0}(x) \\
0 & \text{if } f_{\theta_1}(x) \lt k f_{\theta_0}(x)
\end{cases}
$$

We select $k \ge 0$ and $\gamma$ to get exactly the level $\alpha$.

$$
E_{\theta_0}[\varphi(X)] = P_{\theta_0}(f_{\theta_1} \gt k f_{\theta_0}) + \gamma \ P_{\theta_0}(f_{\theta_1} = k f_{\theta_0}) = \alpha
$$

## 21.16 Example of the Neyman-Pearson Lemma (Normal Mean)

We have a simple random sample of size $n$ from a population $N(\theta, \sigma^2)$ with **known** $\sigma^2$. The parameter $\theta$ can only be $\theta_0$ or $\theta_1$, with $\theta_0 \lt \theta_1$. We want the most powerful test with significance level $\alpha$ for

$$
H_0 : \theta = \theta_0 \qquad \text{vs} \qquad H_1 : \theta = \theta_1
$$

**Step 1. Density of the sample.** It is the product of the $n$ normal densities.

$$
f_\theta(x_1, \dots, x_n) = \frac{1}{(\sqrt{2\pi} \sigma)^n} \exp\left( -\frac{1}{2\sigma^2} \sum_{i=1}^{n} (x_i - \theta)^2 \right)
$$

**Step 2. Comparison of the likelihoods.** The lemma rejects $H_0$ if $f_{\theta_1}(x) \gt k f_{\theta_0}(x)$. The constant factor cancels.

$$
\exp\left( -\frac{1}{2\sigma^2} \sum_{i=1}^{n} (x_i - \theta_1)^2 \right) \gt k \exp\left( -\frac{1}{2\sigma^2} \sum_{i=1}^{n} (x_i - \theta_0)^2 \right)
$$

We take logarithms and expand the squares. The terms $x_i^2$ cancel, and we divide by $n (\theta_1 - \theta_0) \gt 0$, which does not change the direction of the inequality.

$$
\bar x \gt \frac{\theta_0 + \theta_1}{2} + \frac{\sigma^2 \log k}{n (\theta_1 - \theta_0)} =: c
$$

**Step 3. Critical region.** The likelihood ratio is large exactly when the **sample mean** is large, so the lemma gives

$$
\lbrace x \in \mathcal{X} \mid \bar x \gt c \rbrace \subseteq C^\ast \subseteq \lbrace x \in \mathcal{X} \mid \bar x \ge c \rbrace
$$

The distribution is continuous, so $\bar x = c$ has probability $0$, and we can use $\gt$ or $\ge$. We use $C^\ast = \lbrace x \in \mathcal{X} \mid \bar x \gt c \rbrace$.

**Step 4. Critical value.** We do not need to calculate $k$, because we can select $c$ directly to get the level $\alpha$. Under $H_0$, $\bar X_n$ has distribution $N(\theta_0, \sigma^2 / n)$, so $Z := \frac{\bar X_n - \theta_0}{\sigma / \sqrt{n}}$ has distribution $N(0, 1)$.

$$
\alpha = P_{\theta_0}(C^\ast) = P_{\theta_0}\left( Z \gt \frac{c - \theta_0}{\sigma / \sqrt{n}} \right) \quad \Longrightarrow \quad c_\alpha := \theta_0 + z_\alpha \frac{\sigma}{\sqrt{n}}
$$

Here $z_\alpha = \Phi^{-1}(1 - \alpha)$ is the value that $N(0, 1)$ exceeds with probability $\alpha$ (see [18 Confidence Intervals](18-confidence-intervals.md)).

**Conclusion.** The most powerful test rejects $H_0$ if $\bar X_n \gt c_\alpha$, which is the intuitive test of section 21.10. The value $c_\alpha$ does **not depend on $\theta_1$**, so the same test is the most powerful for every $\theta_1 \gt \theta_0$.

This test is also **UMP** for the one-sided hypotheses $\theta \le \theta_0$ vs $\theta \gt \theta_0$. Its size is $\alpha$, because its power is increasing (section 21.10), and each other test with level $\alpha$ also has level $\alpha$ at $\theta_0$, so the lemma applies to it.

**Graphical interpretation.** The figure shows the density of $\bar X_n$ under each hypothesis, where $\beta = \beta(\theta_1)$ is the power.

![Two normal densities of the sample mean with the same width, centered at θ0 under H0 and at θ1 under H1. The threshold c is between the centers. The area α is the right tail of the H0 curve after c, and the area 1 − β is the left tail of the H1 curve before c](Attachments/neyman-pearson-normal-mean.svg)

- **Blue area, $\alpha$.** It is the probability of a type I error.
- **Orange area, $1 - \beta$.** It is the probability of a type II error.

If we move $c$ to the right, $\alpha$ decreases but $1 - \beta$ increases. For a fixed $n$, we cannot decrease the two errors at the same time with this test.

## 21.17 Definition of p-Value

In general, a **small** $\alpha$ gives a **small** rejection region. The decision for one $\alpha$ does not show how strong the evidence is, so it is good practice to give also the **smallest significance level** at which we would reject $H_0$ with the observed sample.

**Definition (p-value).** Let $\lbrace T_\alpha \rbrace_{\alpha \in (0, 1)}$ be a family of tests indexed by the significance level $\alpha$. The **p-value** of the test for the observed sample $x$ is

$$
\hat\alpha(x) := \inf \lbrace \alpha \in (0, 1) \mid T_\alpha(x) = 1 \rbrace
$$

It depends on the observed sample and on the selected test, but not on $\alpha$, so $\hat\alpha(X)$ is a **statistic**.

**Decision.** If the rejection region grows with $\alpha$, as is usual, the p-value gives the decision for every level.

- If $\hat\alpha(x) \lt \alpha$, we **reject** $H_0$ at the level $\alpha$.
- If $\hat\alpha(x) \gt \alpha$, we **do not reject** $H_0$ at the level $\alpha$.

A smaller p-value is thus stronger evidence against $H_0$.

> [!WARNING]
> **A frequent error**
>
> The p-value is not the probability that $H_0$ is true. We calculate it with the assumption that $H_0$ is true.

## 21.18 Example of p-Value (Normal Mean)

The test of section 21.16 with level $\alpha$ rejects $H_0$ if $\bar X_n \gt c_\alpha$. If we observe $\bar x$, the p-value is

$$
\hat\alpha(\bar x) = \inf \lbrace \alpha \in (0, 1) \mid \bar x \gt c_\alpha \rbrace
$$

We substitute $c_\alpha = \theta_0 + z_\alpha \frac{\sigma}{\sqrt{n}}$ and isolate $z_\alpha$.

$$
\hat\alpha(\bar x) = \inf \left\lbrace \alpha \in (0, 1) \mid z_\alpha \lt \frac{\sqrt{n} (\bar x - \theta_0)}{\sigma} \right\rbrace
$$

The function $z_\alpha = \Phi^{-1}(1 - \alpha)$ is **decreasing** in $\alpha$, so the infimum is the $\alpha$ for which the two sides are equal.

$$
\hat\alpha(\bar x) = 1 - \Phi\left( \frac{\sqrt{n} (\bar x - \theta_0)}{\sigma} \right) = P_{\theta_0}(\bar X_n \ge \bar x)
$$

The p-value is thus the probability, **under $H_0$**, of a sample mean at least as large as the observed one.

![Two normal densities of the sample mean with the same width, centered at θ0 under H0 and at θ1 under H1. The observed sample mean is between the centers, and the p-value is the area of the right tail of the H0 curve after it](Attachments/p-value-normal-mean.svg)

The figure is similar to that of section 21.16, but the limit of the area is the **observed** $\bar x$ and not the threshold $c_\alpha$. If $\bar x \gt c_\alpha$, the p-value is smaller than $\alpha$, and we reject $H_0$. The p-value uses only the curve of $H_0$, so it does not depend on $\theta_1$.

## 21.19 Motivation for Likelihood Ratio Tests

UMP tests exist in very structured situations, such as families with a **monotone likelihood ratio**, where the ratio of section 21.15 is a monotone function of a statistic. In section 21.16, this statistic is $\bar x$.

But UMP tests do **not always** exist in general problems or for **two-sided** hypotheses, such as $\theta = \theta_0$ vs $\theta \neq \theta_0$. For a normal mean, the most powerful test rejects $H_0$ for a large $\bar x$ if $\theta_1 \gt \theta_0$, and for a small $\bar x$ if $\theta_1 \lt \theta_0$, so no test is the best for the two sides.

There are two strategies.

- **Restrict the class of tests**, for example to the unbiased or the invariant tests, and search for the best test in it.
- **Compare two fits of the model**, which are the best fit under $H_0$ and the best fit without restrictions. This strategy is broad and systematic, and it gives the **likelihood ratio test (LRT)**.

The LRT uses maximum likelihood directly and is applicable to a large variety of models. If a UMP test or another type of optimal test exists, the LRT **usually** agrees with it.

## 21.20 Definition of Likelihood Ratio Test

**Definition (likelihood ratio).** Let $\ell(\theta; X) = f_\theta(X)$ be the likelihood for the observed sample $X$, and let $\Theta_0 \subseteq \Theta$ be the set of the parameters under $H_0$. The **likelihood ratio** is

$$
\Lambda(X) := \frac{\sup_{\theta \in \Theta_0} \ell(\theta; X)}{\sup_{\theta \in \Theta} \ell(\theta; X)} \in [0, 1]
$$

The numerator is the best fit **restricted** to $H_0$, and the denominator is the best **global** fit. The ratio is not larger than $1$, because $\Theta_0 \subseteq \Theta$.

**Definition (likelihood ratio test).** The **LRT** of level $\alpha$ rejects $H_0$ if $\Lambda(X) \lt c_\alpha$, where we select the threshold $c_\alpha \in (0, 1]$ to respect the level.

$$
\sup_{\theta \in \Theta_0} P_\theta(\Lambda(X) \lt c_\alpha) \le \alpha
$$

**Motivation.**

- If $H_0$ is **true**, the restricted fit and the global fit should be similar, so $\Lambda(X) \approx 1$.
- If $H_1$ is **true**, the global fit is much better than the restricted fit, so $\Lambda(X)$ is **small**.

> [!WARNING]
> **The direction of the ratio changes**
>
> In the Neyman-Pearson lemma, $H_0$ is in the denominator, and we reject it if the ratio is **large**. Here $H_0$ is in the numerator, and we reject it if $\Lambda(X)$ is **small**.

**Relation to the Neyman-Pearson lemma.** If $\Theta = \lbrace \theta_0, \theta_1 \rbrace$ and $\Theta_0 = \lbrace \theta_0 \rbrace$, the condition $\Lambda(x) \lt c_\alpha$ is equivalent to $f_{\theta_1}(x) \gt k f_{\theta_0}(x)$ with $k = 1 / c_\alpha$. The LRT is then the test of the lemma.

## 21.21 MLE and Randomization in the Likelihood Ratio Test

**Relation to the MLE.** Let $\hat\theta_{\text{MLE}}$ be the MLE in the full set $\Theta$, and let $\hat\theta_{\text{MLE}, 0}$ be the MLE **restricted** to $\Theta_0$ (see [20 Point Estimation Techniques](20-point-estimation-techniques.md)).

$$
\hat\theta_{\text{MLE}} \in \underset{\theta \in \Theta}{\arg\max} \ \ell(\theta; X) \qquad \text{and} \qquad \hat\theta_{\text{MLE}, 0} \in \underset{\theta \in \Theta_0}{\arg\max} \ \ell(\theta; X)
$$

If the two exist, each supremum is a maximum, and the likelihood ratio is

$$
\Lambda(X) = \frac{\ell(\hat\theta_{\text{MLE}, 0}; X)}{\ell(\hat\theta_{\text{MLE}}; X)}
$$

**Randomization.** We try to find a $c_\alpha$ that gives exactly the size $\alpha$.

$$
\sup_{\theta \in \Theta_0} P_\theta(\Lambda(X) \lt c_\alpha) = \alpha
$$

Sometimes this $c_\alpha$ does not exist, for example if the distribution of $\Lambda(X)$ is discrete. We can then use a randomized test, as in section 21.15, and select $c$ and $\gamma \in [0, 1]$ to get the size $\alpha$.

$$
\varphi(x) = \begin{cases}
1 & \text{if } \Lambda(x) \lt c \\
\gamma & \text{if } \Lambda(x) = c \\
0 & \text{if } \Lambda(x) \gt c
\end{cases}
$$

If $H_0$ is **simple**, there is always a $c$ and a $\gamma$ with exactly the size $\alpha$. If $H_0$ is **not simple**, this is not guaranteed. The size is also only a supremum, so the probability of a type I error can be smaller than $\alpha$ for some $\theta \in \Theta_0$.

## 21.22 Asymptotic Distribution of the Likelihood Ratio

In many problems, it is difficult or **impossible** to find the exact distribution function of $\Lambda(X)$ under $H_0$, so we cannot find the $c_\alpha$ of an LRT with exactly the size $\alpha$. But for i.i.d. observations we know the **asymptotic distribution** under $H_0$, which gives approximate tests. We use the statistic

$$
T(X) := -2 \log \Lambda(X) \in [0, \infty]
$$

It is a decreasing function of $\Lambda(X)$, so a **small** $\Lambda(X)$ is a **large** $T(X)$. Under $H_0$, there is an $r$ that depends on the problem such that

$$
T(X) \xrightarrow{d} \chi_r^2 \qquad \text{as } n \to \infty
$$

where $\chi_r^2$ is the **chi-squared distribution with $r$ degrees of freedom**. Sections 21.23 and 21.24 give the value of $r$.

**Test with asymptotic size $\alpha$.** We reject $H_0$ if $T(x)$ is larger than $\chi_{r; \alpha}^2$, which is the value that $\chi_r^2$ exceeds with probability $\alpha$ (see [18 Confidence Intervals](18-confidence-intervals.md)).

$$
\varphi_\alpha(x) = \begin{cases}
1 & \text{if } T(x) \gt \chi_{r; \alpha}^2 \\
0 & \text{if } T(x) \le \chi_{r; \alpha}^2
\end{cases}
$$

For a large $n$, the probability of a type I error is thus approximately $\alpha$, and we do not need the exact distribution of $\Lambda(X)$.

## 21.23 Wilks' Theorem (Simple Null Hypothesis)

**Theorem (asymptotic distribution of the LRT, simple $H_0$).** Let $X_1, \dots, X_n$ be i.i.d. with density or probability function $f_\theta$, where $\theta$ is one-dimensional, and let $f_\theta$ satisfy regularity conditions similar to those for the asymptotic normality of the MLE (see [20 Point Estimation Techniques](20-point-estimation-techniques.md)). For the test

$$
H_0 : \theta = \theta_0 \qquad \text{vs} \qquad H_1 : \theta \neq \theta_0
$$

we have, under $H_0$,

$$
-2 \log \Lambda(X) \xrightarrow{d} \chi_1^2 \qquad \text{as } n \to \infty
$$

**Example (normal mean).** For $N(\theta, \sigma^2)$ with known $\sigma^2$, the MLE is $\bar X_n$, and the distribution is exactly $\chi_1^2$ for every $n$, because the statistic is the square of a $N(0, 1)$ variable.

$$
-2 \log \Lambda(X) = \frac{1}{\sigma^2} \left( \sum_{i=1}^{n} (X_i - \theta_0)^2 - \sum_{i=1}^{n} (X_i - \bar X_n)^2 \right) = \left( \frac{\bar X_n - \theta_0}{\sigma / \sqrt{n}} \right)^2
$$

The LRT thus rejects $H_0$ if $\bar X_n$ is far from $\theta_0$ on **either side**.

## 21.24 Wilks' Theorem (General Case)

**Theorem (asymptotic distribution of the LRT, composite $H_0$).** Let $\Theta \subseteq \mathbb{R}^k$, and let $r$ **smooth restrictions** define $H_0$. That is, $k - r$ free parameters $\vartheta$ describe $\Theta_0$,

$$
\Theta_0 = \lbrace g(\vartheta) \mid \vartheta \in \mathcal{O} \rbrace
$$

where $\mathcal{O} \subseteq \mathbb{R}^{k-r}$ is open, and $g : \mathcal{O} \to \mathbb{R}^k$ is a $\mathcal{C}^1$ function whose derivative $\frac{\partial g}{\partial \vartheta}$ has full rank. If $X_1, \dots, X_n$ are i.i.d. with density or probability function $f_\theta$, and similar regularity conditions are satisfied, then, under $H_0$,

$$
-2 \log \Lambda(X) \xrightarrow{d} \chi_r^2 \qquad \text{as } n \to \infty
$$

A **composite** hypothesis is one that is not simple. The degrees of freedom are the **number of restrictions**, which is the difference between the dimensions of the two sets.

$$
r = \dim \Theta - \dim \Theta_0 = k - (k - r)
$$

**Example (one restriction in two dimensions).** We test $H_0 : \theta_1 = 0$ in a model with $\theta = (\theta_1, \theta_2) \in \mathbb{R}^2$, where $\theta_1$ and $\theta_2$ are the two components of $\theta$.

- The full set is $\Theta = \mathbb{R}^2$, with dimension $k = 2$.
- The set under $H_0$ is $\Theta_0 = \lbrace (0, \theta_2) \mid \theta_2 \in \mathbb{R} \rbrace$, with dimension $k - r = 1$, so there is $r = 1$ restriction.
- The parametrization is $g(\vartheta) = (0, \vartheta)$, with $\vartheta \in \mathbb{R}$.

Thus $-2 \log \Lambda(X) \xrightarrow{d} \chi_1^2$ under $H_0$. For $\alpha = 0.05$, we reject $H_0$ if $-2 \log \Lambda(x) \gt \chi_{1; 0.05}^2 \approx 3.84$.
