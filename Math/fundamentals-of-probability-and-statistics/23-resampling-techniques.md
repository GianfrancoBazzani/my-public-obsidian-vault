# 23 Resampling Techniques

**Resampling techniques** estimate the accuracy of a statistic, such as its variance, from new samples that we take from the observed data. This note starts with the traditional approach, whose weaknesses are the motivation for these techniques.

## 23.1 Traditional Approach

An estimate is only useful if we know how accurate it is, so a key step of a statistical analysis is to estimate a **measure of accuracy** of a statistic, such as its variance. The **traditional approach** has two steps.

1. Derive a theoretical formula for the measure from a **postulated model**.
2. Replace the unknown quantities of the formula with their estimates from the sample, which gives its **empirical analogue**.

Let $X_1, X_2, \dots, X_n$ be i.i.d. with distribution $F = F_\theta$, where $\theta \in \Theta$, and let $T_n = T(X_1, X_2, \dots, X_n)$ be a statistic. We want to know

$$
V_F[T_n] = V_F[T(X_1, X_2, \dots, X_n)]
$$

The subscript shows that the variance depends on the distribution $F$, which is unknown.

**Case 1 (simple statistic).** The variance has an explicit formula $H(\theta)$, and we replace $\theta$ with an estimate $\hat\theta$.

$$
V_F[T_n] = H(\theta) \qquad \Longrightarrow \qquad \hat V[T_n] = H(\hat\theta)
$$

For example, the sample mean has $V_F[\bar X_n] = \sigma^2 / n$, which we estimate with $S^2 / n$.

**Case 2 (complex statistic).** In general there is no explicit formula, and we use an **asymptotic approximation**. If there is a limit $a^2(F)$ such that

$$
n \ V_F[T_n] \to a^2(F) \qquad \text{as } n \to \infty
$$

then $V_F[T_n] \approx a^2(F) / n$ for large $n$. The limit depends on the unknown $F$, so we can replace $F$ with the **empirical distribution function** $F_n^\ast$ (see [15 Introduction to Statistical Inference](15-introduction-to-statistic-inference.md)).

$$
\hat V[T_n] \approx \frac{a^2(F_n^\ast)}{n} \qquad \text{with} \qquad F_n^\ast(x) = \frac{1}{n} \sum_{i=1}^{n} \mathbf 1_{\lbrace X_i \le x \rbrace}
$$

## 23.2 Weaknesses of the Traditional Approach

- **Large samples.** An asymptotic approximation, such as $a^2(F) / n$, can need a very large $n$ to be accurate.
- **Dependence on the model.** If the postulated model is slightly wrong, the estimators of the accuracy can stop being valid.
- **Ad hoc derivations.** Each problem needs its own theoretical formula or approximation, which can be difficult to derive and needs mathematical skill.
- **Impossible derivations.** For some problems, it is very complicated or impossible to derive the limit variance.
- **Complex formulas.** A formula can exist but be too complicated for practical use.

These weaknesses are the motivation for resampling methods, such as the **jackknife** and the **bootstrap**, which replace the theoretical derivation with repeated calculations on the observed data.

## 23.3 Idea of the Bootstrap

We want to measure the variability of an estimator $T_n = T(X_1, X_2, \dots, X_n)$ of $\theta$. With the distribution $F$, we could generate many samples and see how much $T_n$ changes. But $F$ is unknown, so the bootstrap replaces the population with the **empirical distribution** of the sample, which has two equivalent forms.

$$
F_n^\ast(x) = \frac{1}{n} \sum_{i=1}^{n} \mathbf 1_{\lbrace X_i \le x \rbrace} \qquad \Longleftrightarrow \qquad P^\ast = \frac{1}{n} \sum_{i=1}^{n} \delta_{X_i}
$$

Here $F_n^\ast$ is the distribution function and $P^\ast$ is the corresponding probability measure. The Dirac measure $\delta_{X_i}$ puts all the probability at $X_i$, so $P^\ast$ gives probability $\frac{1}{n}$ to each observation.

**Definition (bootstrap sample).** A **bootstrap sample** is a sample of size $n$ from the empirical distribution, and the same statistic applied to it is the **bootstrap replicate** $T_n^\ast$.

$$
X_1^\ast, X_2^\ast, \dots, X_n^\ast \ \overset{\text{iid}}{\sim} \ F_n^\ast \qquad \text{and} \qquad T_n^\ast = T(X_1^\ast, X_2^\ast, \dots, X_n^\ast)
$$

This is equivalent to **resampling with replacement**, that is, to draw $n$ values from the original data and put each value back before the next draw. A bootstrap sample can thus repeat some observations and omit others. Without replacement, it would always contain the same $n$ values.

> [!NOTE]
> **Key idea**
>
> The sample takes the place of the population, and the bootstrap samples take the place of the sample. The variability of $T_n^\ast$ between bootstrap samples estimates the variability of $T_n$ between real samples.

## 23.4 Bootstrap Variance

**Definition (bootstrap variance).** Let $T_n = T(X_1, X_2, \dots, X_n)$ be a statistic, and let $X_1^\ast, X_2^\ast, \dots, X_n^\ast$ be a bootstrap sample. The **bootstrap variance** of $T_n$ is

$$
v_{\text{BT}} := V^\ast[T(X_1^\ast, \dots, X_n^\ast) \mid X_1, \dots, X_n]
$$

where $V^\ast[\ \cdot \mid X_1, \dots, X_n]$ is the variance **conditional** on the observed sample. The data are fixed, because they define $F_n^\ast$, and only the resampling is random.

**Integral form.** The $n$ values of a bootstrap sample are independent, so their joint distribution is the product measure $(P^\ast)^n$ on $\mathbb{R}^n$. For $x = (x_1, x_2, \dots, x_n)$,

$$
v_{\text{BT}} = \int \left( T(x) - E^\ast[T_n^\ast] \right)^2 d(P^\ast)^n(x) \qquad \text{with} \qquad E^\ast[T_n^\ast] = \int T(x) \ d(P^\ast)^n(x)
$$

$P^\ast$ is discrete, so each integral is a finite sum. It has $n^n$ terms, one for each ordered selection of $n$ observations with replacement, and each selection has probability $1 / n^n$.

**Consistency.** By the Glivenko-Cantelli theorem, $F_n^\ast$ converges uniformly to $F$ almost surely (see [15 Introduction to Statistical Inference](15-introduction-to-statistic-inference.md)). Under regularity conditions, this makes it possible to prove that $v_{\text{BT}}$ is **consistent** for some statistics, that is,

$$
\frac{v_{\text{BT}}}{V_F[T_n]} \xrightarrow{p} 1 \qquad \text{as } n \to \infty
$$

> [!WARNING]
> **The bootstrap variance is not always consistent**
>
> Sufficient conditions are difficult to prove, because $v_{\text{BT}}$ can fail in cases that look regular. An example is the sample median of a population with very heavy tails.

## 23.5 Example of the Bootstrap Variance (Mean)

For $T_n = \bar X_n$, we can calculate $v_{\text{BT}}$ exactly. The bootstrap replicate is $\bar X_n^\ast = \frac{1}{n} \sum_{i=1}^{n} X_i^\ast$.

**Step 1. Expected value.** All the $X_i^\ast$ have distribution $P^\ast$, so

$$
E^\ast[\bar X_n^\ast] = \frac{1}{n} \sum_{i=1}^{n} E^\ast[X_i^\ast] = \int x \ dP^\ast(x) = \frac{1}{n} \sum_{i=1}^{n} X_i = \bar X_n
$$

**Step 2. Variance of the mean.** The $X_i^\ast$ are i.i.d. under $P^\ast$, so

$$
V^\ast[\bar X_n^\ast] = \frac{1}{n^2} \sum_{i=1}^{n} V^\ast[X_i^\ast] = \frac{1}{n} V^\ast[X_1^\ast]
$$

**Step 3. Variance of one value.** By step 1, $X_1^\ast$ has mean $\bar X_n$, so its variance is the sample variance with the divisor $n$, which we call $\hat\sigma^2$.

$$
V^\ast[X_1^\ast] = \int (x - \bar X_n)^2 \ dP^\ast(x) = \frac{1}{n} \sum_{i=1}^{n} (X_i - \bar X_n)^2 = \hat\sigma^2
$$

**Result.** The bootstrap variance of the sample mean is

$$
v_{\text{BT}} = \frac{\hat\sigma^2}{n} = \frac{1}{n^2} \sum_{i=1}^{n} (X_i - \bar X_n)^2
$$

**Comparison with the traditional approach.** The theoretical formula is $V_F[\bar X_n] = H(\sigma^2) = \sigma^2 / n$. If we replace $\sigma^2$ with $\hat\sigma^2$, which is its MLE for a normal population, the two approaches give the **same result**.

$$
\hat V[\bar X_n] = H(\hat\sigma^2) = \frac{\hat\sigma^2}{n} = v_{\text{BT}}
$$

With the unbiased estimator $S^2$, as in section 23.1, the traditional estimate is $S^2 / n = \frac{n}{n-1} v_{\text{BT}}$. The difference disappears as $n$ grows.

## 23.6 Example of the Bootstrap Variance (Median)

The median is not an average of the observations, so the steps of section 23.5 do not apply. But we can still calculate $v_{\text{BT}}$ exactly, because the median of a bootstrap sample can only be one of the observed values.

**Statistic.** Let $X_{(1)} \le X_{(2)} \le \dots \le X_{(n)}$ be the **order statistics**, which are the observations in increasing order. The **sample median** is the quantile of order $\frac{1}{2}$ of $F_n^\ast$, with the generalized inverse of [7 Random Variables](07-random-variables.md). For an odd size $n = 2m - 1$, it is the central observation.

$$
T_n = (F_n^\ast)^{-1}\left( \tfrac{1}{2} \right) = X_{(m)}
$$

**Distribution of the replicate.** The bootstrap replicate is the median $X_{(m)}^\ast$ of the bootstrap sample. We assume that the observations are all different, and we define

$$
p_k := P^\ast\left( X_{(m)}^\ast = X_{(k)} \mid X_1, \dots, X_n \right) \qquad \text{for } k = 1, 2, \dots, n
$$

**Bootstrap variance.** Given the sample, $X_{(m)}^\ast$ is a discrete variable that takes the value $X_{(k)}$ with probability $p_k$. Its variance is thus

$$
v_{\text{BT}} = V^\ast[X_{(m)}^\ast] = E^\ast\left[ \left( X_{(m)}^\ast - E^\ast[X_{(m)}^\ast] \right)^2 \right] = \sum_{k=1}^{n} p_k \left( X_{(k)} - \sum_{j=1}^{n} p_j X_{(j)} \right)^2
$$

**Calculation of the probabilities.** Each $X_i^\ast$ is at most $X_{(k)}$ with probability $\frac{k}{n}$, so the number of values that are at most $X_{(k)}$ has a binomial distribution with parameters $n$ and $\frac{k}{n}$. The median is larger than $X_{(k)}$ exactly when this number is at most $m - 1$.

$$
P^\ast\left( X_{(m)}^\ast \gt X_{(k)} \mid X_1, \dots, X_n \right) = \sum_{j=0}^{m-1} \binom{n}{j} \left( \frac{k}{n} \right)^j \left( 1 - \frac{k}{n} \right)^{n-j}
$$

The median is equal to $X_{(k)}$ if it is larger than $X_{(k-1)}$ but not larger than $X_{(k)}$. We thus subtract the probability for $k$ from the probability for $k - 1$, with $0^0 = 1$.

$$
p_k = \sum_{j=0}^{m-1} \binom{n}{j} \frac{(k-1)^j (n-k+1)^{n-j} - k^j (n-k)^{n-j}}{n^n}
$$

The probabilities $p_k$ depend only on $n$ and $k$, not on the data or on $F$. For example, for $n = 3$ they are $\frac{7}{27}$, $\frac{13}{27}$ and $\frac{7}{27}$.

## 23.7 Monte Carlo Approximation of the Bootstrap

The definition of $v_{\text{BT}}$ is **theoretical**. In real problems, it is rarely an explicit function of $X_1, X_2, \dots, X_n$, and the exact sum of section 23.4 has too many terms (for $n = 20$, $n^n \approx 10^{26}$). But $F_n^\ast$ is known, so we can generate as many bootstrap samples as we want and approximate $v_{\text{BT}}$ with the **Monte Carlo** method.

**Definition (Monte Carlo bootstrap variance).** Let $X_b^\ast = (X_{1b}^\ast, X_{2b}^\ast, \dots, X_{nb}^\ast)$, for $b = 1, 2, \dots, B$, be independent bootstrap samples from $F_n^\ast$, and let $T_{n,b}^\ast = T(X_b^\ast)$ be the statistic of the sample $b$. The Monte Carlo approximation of $v_{\text{BT}}$ is

$$
v_{\text{BT}}^{(B)} := \frac{1}{B} \sum_{b=1}^{B} \left( T_{n,b}^\ast - \bar T_n^\ast \right)^2 \qquad \text{with} \qquad \bar T_n^\ast = \frac{1}{B} \sum_{b=1}^{B} T_{n,b}^\ast
$$

In practice, the method has three steps.

1. Draw $B$ samples of size $n$ with replacement from the original data.
2. Calculate the statistic on each sample.
3. Calculate the variance of the $B$ results.

**Convergence.** For the observed sample, the $T_{n,b}^\ast$ are i.i.d. with variance $v_{\text{BT}}$. By the strong law of large numbers (see [12 Law of Large Numbers](12-law-of-large-numbers.md)),

$$
v_{\text{BT}}^{(B)} \xrightarrow{\text{a.s.}} v_{\text{BT}} \qquad \text{as } B \to \infty
$$

**Two approximations.** The method estimates $V_F[T_n]$ in two steps, and each step needs a different number to be large.

$$
v_{\text{BT}}^{(B)} \ \underset{B \text{ large}}{\approx} \ v_{\text{BT}} \ \underset{n \text{ large}}{\approx} \ V_F[T_n]
$$

- **Large $B$.** For a fixed $n$, $v_{\text{BT}}^{(B)}$ approximates $v_{\text{BT}}$. We control this error, because we select $B$.
- **Large $n$.** If $v_{\text{BT}}$ is consistent, it approximates $V_F[T_n]$. This error depends on the data that we have.

Thus, if $v_{\text{BT}}$ is consistent, $v_{\text{BT}}^{(B)}$ approximates $V_F[T_n]$ when $n$ is larger than some $n_0$ and $B$ is larger than some $B_0(n)$, which depends on $n$.

> [!WARNING]
> **A larger $B$ does not replace data**
>
> For a fixed $n$, a very large $B$ only brings us closer to $v_{\text{BT}}$, not to $V_F[T_n]$. The bootstrap samples contain no information that is not in the original sample.

## 23.8 Hybrid Bootstrap Confidence Intervals

In many problems, there is no pivotal quantity or other method to construct a confidence interval for $\theta$ (see [18 Confidence Intervals](18-confidence-intervals.md)). A usual solution is the **hybrid bootstrap**. It starts from the distribution of the error $\hat\theta_n - \theta$, as the classical method does, but it estimates this distribution with the bootstrap.

**Distribution of the error.** Let $\hat\theta_n$ be an estimator of $\theta$, and let $\iota \gt 0$ be a fixed constant such that $n^\iota (\hat\theta_n - \theta)$ has a limit distribution, usually $\iota = \frac{1}{2}$. We want to know the distribution function

$$
H_n(x) = P\left( n^\iota (\hat\theta_n - \theta) \le x \right)
$$

It is unknown, because it depends on $F$ and $\theta$. In the bootstrap, the replicate $\hat\theta_n^\ast$ takes the place of $\hat\theta_n$, and $\hat\theta_n$ takes the place of $\theta$. This gives

$$
H_{\text{BT}}(x) = P^\ast\left( n^\iota (\hat\theta_n^\ast - \hat\theta_n) \le x \right)
$$

which we can calculate from the sample, usually with Monte Carlo (see section 23.7).

**Approximation.** Asymptotic theory shows that, under some conditions, $H_{\text{BT}}$ approximates $H_n$ for large $n$. They are functions, so we need a norm to measure the distance between them, such as the supremum norm of [15 Introduction to Statistical Inference](15-introduction-to-statistic-inference.md).

**Lower confidence bound.** An approximate lower bound for $\theta$ with confidence level $1 - \alpha$ is

$$
\underline\theta_{\text{HB}} = \hat\theta_n - n^{-\iota} H_{\text{BT}}^{-1}(1 - \alpha)
$$

If we solve $\underline\theta_{\text{HB}} \le \theta$ for the error, we get its probability.

$$
P\left( \underline\theta_{\text{HB}} \le \theta \right) = P\left( n^\iota (\hat\theta_n - \theta) \le H_{\text{BT}}^{-1}(1 - \alpha) \right) \to 1 - \alpha \qquad \text{as } n \to \infty
$$

The limit is $1 - \alpha$ because $H_{\text{BT}}^{-1}(1 - \alpha)$ approximates the quantile of order $1 - \alpha$ of $n^\iota (\hat\theta_n - \theta)$.

**Upper bound and two-sided interval.** The same method with other quantiles of $H_{\text{BT}}$ gives the upper bound

$$
\overline\theta_{\text{HB}} = \hat\theta_n - n^{-\iota} H_{\text{BT}}^{-1}(\alpha)
$$

and the two-sided interval with approximate confidence level $1 - \alpha$

$$
\left[ \hat\theta_n - n^{-\iota} H_{\text{BT}}^{-1}\left( 1 - \tfrac{\alpha}{2} \right), \ \hat\theta_n - n^{-\iota} H_{\text{BT}}^{-1}\left( \tfrac{\alpha}{2} \right) \right]
$$

The **upper** quantile gives the **lower** limit, because we subtract the error from $\hat\theta_n$.

**Calculation in practice.** Let $q_\beta^\ast$ be the quantile of order $\beta$ of the replicates $\hat\theta_n^\ast$. Then $H_{\text{BT}}^{-1}(\beta) = n^\iota (q_\beta^\ast - \hat\theta_n)$, so $n^\iota$ cancels and the interval is

$$
\left[ 2 \hat\theta_n - q_{1 - \alpha/2}^\ast, \ 2 \hat\theta_n - q_{\alpha/2}^\ast \right]
$$

We thus do not need $\iota$ to calculate the interval, only to justify it.
