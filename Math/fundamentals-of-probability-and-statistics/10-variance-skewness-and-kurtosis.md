# 10 Variance, Skewness and Kurtosis

## 10.1 Measures of Dispersion

The **dispersion** of a random variable $X$ measures the variability of its values around its mean $\mu = E[X]$ (see [9 Expected Value](09-expected-value.md)). A **measure of dispersion** is a number that gives the size of this variability.

The dispersion tells us how well the mean represents $X$. With a larger dispersion, $X$ takes more diverse values, and the mean is a less accurate representation of the variable. With a small dispersion, the values of $X$ stay near the mean, and the mean is a good summary of $X$.

For example, let $X = 5$ with probability $1$, and let $Y$ be $0$ or $10$, each with probability $\frac{1}{2}$. The two variables have the same mean, $E[X] = E[Y] = 5$. For $X$, the mean is exact, because $X$ has no dispersion. For $Y$, the mean is a value that $Y$ never takes, because each value of $Y$ is at the distance $5$ from the mean.

There are different measures of dispersion, and the most important ones are the variance and the standard deviation. But the mean deviation is a more intuitive measure, so we start with it.

### 10.1.1 Mean Deviation

The **mean deviation** about the mean, $D(X)$, measures the deviations of the values of $X$ from the mean in absolute value, and then calculates their expected value.

$$
D(X) = E[|X - \mu|] = \int_{C_X} |x - \mu| f(x) dx
$$

For a discrete $X$, the definition is the same with a sum in place of the integral, $D(X) = \sum_i |x_i - \mu| p_i$.

A smaller $D(X)$ means smaller deviations of $X$ from $\mu$, so a smaller dispersion and a mean that represents $X$ better.

The absolute value is necessary. Without it, the properties of the expectation give

$$
E[X - \mu] = E[X] - E[\mu] = \mu - \mu = 0
$$

for every $X$, which is the central moment $\mu_1$. The positive and the negative deviations cancel, so the result is always $0$ and gives no information about the dispersion.

In the example, $D(X) = 0$ and $D(Y) = 5$. For a fair die, the deviations from $\mu = 3.5$ are $2.5, 1.5, 0.5, 0.5, 1.5, 2.5$, so $D(X) = \frac{9}{6} = 1.5$.

## 10.2 Variance

A measure of dispersion must be the expected value of a quantity that is never negative, so that the deviations in opposite directions cannot cancel. The absolute value is one solution, and a square is the usual one because $|x - \mu|$ is not differentiable at $x = \mu$, whereas squaring gives a smooth function with clean algebraic properties. The **variance** uses the square of the deviations, and it is one of the most used measures of dispersion.

$$
V[X] = \sigma^2 = \mu_2 = E[(X - \mu)^2] = \int_{C_X} (x - \mu)^2 f(x) dx
$$

For a discrete $X$, the definition is the same with a sum in place of the integral, $V[X] = \sum_i (x_i - \mu)^2 p_i$.

The variance is the mean of the squared deviations from $\mu$, and it is the central moment of order $2$ (see [9 Expected Value](09-expected-value.md)). A smaller variance means smaller deviations of $X$ from $\mu$ and a smaller dispersion, so the mean $\mu$ represents $X$ better.

In the example of 10.1, $V[X] = 0$ and $V[Y] = 25$. For a fair die, $V[X] = \frac{35}{12} \approx 2.92$.

### 10.2.1 Properties of the Variance

Let $X$ and $Y$ be random variables with finite variances, and let $c$ be a constant. Most of these properties come from the properties of the expectation operator (see [9 Expected Value](09-expected-value.md)).

- **Non-negativity.** $V[X] \ge 0$, because $(X - \mu)^2$ is never negative.
- **Constants.** $V[c] = 0$, because $E[c] = c$, so the deviation $c - c$ is always $0$. In the example of 10.1, $X = 5$ is a constant, so $V[X] = 0$.
- **Calculation formula.** $V[X] = E[X^2] - E^2[X]$, where $E^2[X] = (E[X])^2$. Linearity and the property of constants give $E[X^2 - 2\mu X + \mu^2] = E[X^2] - 2\mu E[X] + \mu^2 = E[X^2] - \mu^2$, which is the case $k = 2$ of the König–Huygens–Steiner theorem. We need only $E[X]$ and $E[X^2]$, and not the deviation of each value. For a fair die, $V[X] = \frac{91}{6} - 3.5^2 = \frac{35}{12}$.
- **Sum and difference.** $V[X \pm Y] = V[X] + V[Y] \pm 2 \text{Cov}[X, Y]$, with the **covariance** $\text{Cov}[X, Y] = E[(X - \mu_X)(Y - \mu_Y)]$ (see [11 Covariance and Correlation](11-covariance-and-correlation.md)), which measures how $X$ and $Y$ vary together. It is the middle term of the square $\left((X - \mu_X) \pm (Y - \mu_Y)\right)^2$. If $X$ and $Y$ are independent, $\text{Cov}[X, Y] = E[XY] - E[X] E[Y] = 0$, so $V[X \pm Y] = V[X] + V[Y]$, and the variance of the difference is also a sum. For two independent fair dice, $V[X + Y] = \frac{35}{6}$. For $Y = X$, $\text{Cov}[X, X] = V[X]$, so $V[2X] = 4 V[X]$, which agrees with the scale property.
- **Translation.** $V[X \pm c] = V[X]$, because the mean also changes by $\pm c$, so the deviation $(X \pm c) - (\mu \pm c) = X - \mu$ does not change. A translation moves the distribution, but it does not change its dispersion.
- **Scale.** $V[cX] = c^2 V[X]$, because the deviation $c(X - \mu)$ has the square $c^2 (X - \mu)^2$. If $X$ changes from euros to cents, with $c = 100$, the variance becomes $10000$ times larger.

## 10.3 Standard Deviation

The **standard deviation** is another frequently used measure of dispersion, and it is closely related to the variance. It is the positive square root of the variance.

$$
\sigma[X] = +\sqrt{\sigma^2} = +\sqrt{E[(X - \mu)^2]}
$$

The variance squares the deviations, so its units are the square of the units of $X$. For example, if $X$ is in euros, $V[X]$ is in euros squared. The standard deviation has the same units as $X$ and its mean, so its interpretation is clearer and more intuitive. In algebraic work and proofs, however, always operate with variances and take the square root only at the end.

In the example of 10.1, $\sigma[X] = 0$ and $\sigma[Y] = \sqrt{25} = 5$, which is the distance of each value of $Y$ from the mean. For a fair die, $\sigma[X] = \sqrt{\frac{35}{12}} \approx 1.71$.

### 10.3.1 Properties of the Standard Deviation

Each property of the variance in 10.2.1 gives a property of the standard deviation, because $\sigma[X]$ is the positive square root of $V[X]$.

- **Non-negativity.** $\sigma[X] \ge 0$. The positive square root is never negative, and it always exists, because $V[X] \ge 0$.
- **Constants.** $\sigma[c] = +\sqrt{0} = 0$.
- **Calculation formula.** $\sigma[X] = +\sqrt{E[X^2] - E^2[X]}$. For a fair die, $\sigma[X] = \sqrt{\frac{91}{6} - 3.5^2} \approx 1.71$.
- **Sum and difference.** $\sigma[X \pm Y] = +\sqrt{V[X] + V[Y] \pm 2 \text{Cov}[X, Y]}$. The standard deviations do not add, even for independent variables. For two independent fair dice, $\sigma[X + Y] = \sqrt{\frac{35}{6}} \approx 2.42$, but $\sigma[X] + \sigma[Y] \approx 3.42$.
- **Translation.** $\sigma[X \pm c] = \sigma[X]$.
- **Scale.** $\sigma[cX] = |c| \sigma[X]$, because $+\sqrt{c^2} = |c|$. If $X$ changes from euros to cents, the standard deviation becomes $100$ times larger. For $c = -1$, $\sigma[-X] = \sigma[X]$.

## 10.4 Other Measures of Dispersion

The variance and the standard deviation are the main measures of dispersion, but there are also others, such as the range and the coefficient of variation.

- **Range.** The **range**, also called the amplitude, is the interval between the minimum and the maximum values of $X$, with the length $x_{\max} - x_{\min}$. It is a very simple measure and it gives little information, because it uses only the minimum and the maximum values. For a fair die, the range is $6 - 1 = 5$, and for $Y$ in the example of 10.1, it is $10 - 0 = 10$. If the support is not bounded, such as for the exponential distribution, the range is infinite.
- **Coefficient of variation.** The **coefficient of variation** gives the standard deviation as a percentage of the mean, so it measures the relative dispersion. It is dimensionless and independent of the scale, and it exists only for $\mu \neq 0$.

$$
C_V = \frac{\sigma}{|\mu|}
$$

For a fair die, $C_V = \frac{1.71}{3.5} \approx 0.49$, so the standard deviation is 49% of the mean. If $X$ changes from euros to cents, $\sigma$ and $|\mu|$ both become $100$ times larger, so $C_V$ does not change. For this reason, $C_V$ can compare the dispersion of variables with different units or different means.

## 10.5 Mean Squared Error

The **mean squared error** (MSE) measures the dispersion of the values of $X$ around a value $c$. It is the expected value of the squared differences between each value of $X$ and $c$.

$$
MSE(c) = E[(X - c)^2]
$$

The variance is the mean squared error around the mean, $V[X] = MSE(\mu)$ with $c = E[X]$. The mean squared error has its minimum at $c = E[X]$, so the dispersion around the mean is smaller than the dispersion around every other value. The reason is that $X - c = (X - \mu) + (\mu - c)$, and the middle term of the square has the expected value $2(\mu - c) E[X - \mu] = 0$, so

$$
MSE(c) = V[X] + (\mu - c)^2 \ge V[X]
$$

This is the result of the Huygens–Steiner theorem in [9 Expected Value](09-expected-value.md). For a fair die, $MSE(3) = \frac{35}{12} + 0.5^2 = \frac{19}{6} \approx 3.17$, which is larger than $V[X] = \frac{35}{12} \approx 2.92$. In statistics, when $X$ is an estimator $\hat{\theta}$ of an unknown parameter $c = \theta$, this identity becomes the **bias–variance decomposition**, $MSE(\hat{\theta}) = V[\hat{\theta}] + (\text{Bias}(\hat{\theta}))^2$.

## 10.6 Standardization of a Random Variable

A normal random variable $X$ with the mean $\mu$ and the standard deviation $\sigma$ can be **standardized**, which means that we transform it into a normal variable with the mean $0$ and the standard deviation $1$ (see [6 Distribution Functions](06-distribution-functions.md)). The **standardized variable** $X^\ast$ is $X$ minus its mean, divided by its standard deviation.

$$
X^\ast = \frac{X - \mu}{\sigma}
$$

The properties of the expectation and of the variance give the mean and the variance of $X^\ast$.

$$
E[X^\ast] = \frac{E[X] - \mu}{\sigma} = 0 \qquad V[X^\ast] = \frac{V[X - \mu]}{\sigma^2} = \frac{\sigma^2}{\sigma^2} = 1
$$

These two results are true for every $X$ with $\sigma > 0$. But $X^\ast$ is normal only if $X$ is normal, because a linear transformation of a normal variable is also normal. Thus with a simple transformation, each normal variable becomes the standard normal variable, with $E[X^\ast] = 0$ and $V[X^\ast] = 1$.

$X^\ast$ has no units, and it gives the distance of $X$ from its mean in standard deviations. For example, if $X$ is normal with $\mu = 100$ and $\sigma = 15$, the value $x = 130$ gives $x^\ast = \frac{130 - 100}{15} = 2$, so it is $2$ standard deviations above the mean.

## 10.7 Skewness

The measures of **skewness** give the degree of symmetry of a distribution.

- **Symmetric distribution.** The distribution is the same on the two sides of the mean, with $f(\mu + x) = f(\mu - x)$ for each $x$, so the positive and the negative deviations balance.
- **Asymmetric distribution.** The deviations on one side are larger. The distribution is skewed to the right, or positively skewed, if the positive deviations are larger, with a long tail to the right. It is skewed to the left, or negatively skewed, if the negative deviations are larger, with a long tail to the left.

The **coefficient of skewness** is the central moment of order $3$ divided by $\sigma^3$.

$$
g_3 = \frac{E[(X - \mu)^3]}{\sigma^3} = \frac{\mu_3}{\sigma^3}
$$

The cube keeps the sign of each deviation, so the large positive deviations make $g_3$ positive and the large negative deviations make it negative. The division by $\sigma^3$ removes the units, so $g_3$ does not change with the scale, and $g_3 = E[(X^\ast)^3]$ for the standardized variable.

- **$g_3 = 0$.** A symmetric distribution has $g_3 = 0$. The converse is false, because some asymmetric distributions also have $g_3 = 0$.
- **$g_3 > 0$.** The distribution is skewed to the right.
- **$g_3 < 0$.** The distribution is skewed to the left.

For a fair die, the distribution is symmetric about $3.5$, so $g_3 = 0$. For the exponential distribution, $\mu_3 = \frac{2}{\lambda^3}$ and $\sigma = \frac{1}{\lambda}$ (see [9 Expected Value](09-expected-value.md)), so $g_3 = 2$ for every $\lambda$, which shows its long tail to the right.

## 10.8 Kurtosis

The **kurtosis** measures the weight of the tails of a distribution, which is the contribution of the values far from the mean. The **coefficient of kurtosis** is the central moment of order $4$ divided by $\sigma^4$.

$$
g_4 = \frac{E[(X - \mu)^4]}{\sigma^4} = \frac{\mu_4}{\sigma^4}
$$

The fourth power makes all the deviations positive and gives much more weight to the large deviations, so $g_4$ is large when the tails are heavy. The division by $\sigma^4$ removes the units, so $g_4 = E[(X^\ast)^4]$ for the standardized variable.

The kurtosis of a normal distribution is $3$ for every $\mu$ and $\sigma$, so it is the reference for classifying distributions by tail weight. Because of this, many textbooks and software libraries report **excess kurtosis** $g_4 - 3$ instead of $g_4$, so that a normal distribution has excess kurtosis $0$. Always check which convention is used.

- **Mesokurtic** ($g_4 = 3$, excess $0$). Tails like those of the normal distribution.
- **Leptokurtic** ($g_4 > 3$, excess $> 0$). Heavier tails (e.g., exponential, where $\alpha_4 = \frac{24}{\lambda^4}$ and König–Huygens–Steiner give $\mu_4 = \frac{9}{\lambda^4}$ and $g_4 = 9$).
- **Platykurtic** ($g_4 < 3$, excess $< 0$). Lighter tails (e.g., fair die, where $\mu_4 = \frac{707}{48}$ and $\sigma^4 = \left(\frac{35}{12}\right)^2$ give $g_4 = \frac{2121}{1225} \approx 1.73$).

> [!NOTE]
> **Role in finance**
>
> In risk management, heavier tails usually increase VaR and required capital at high confidence levels, but not at every level. With equal variance, a Student's t with $5$ degrees of freedom has a larger VaR than the normal at 99% ($2.61 \sigma$ against $2.33 \sigma$) and a smaller one at 95% ($1.56 \sigma$ against $1.64 \sigma$). In option pricing, skewness and excess kurtosis relative to the normal assumption of Black–Scholes appear in the **volatility skew and smile**. Market demand for out-of-the-money puts as downside protection bids up their prices, and pricing models calibrate to that implied distribution rather than adding fat tails for prudence.
