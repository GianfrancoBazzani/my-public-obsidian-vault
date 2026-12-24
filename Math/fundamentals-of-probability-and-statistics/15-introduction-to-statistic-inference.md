# 15 Introduction to Statistical Inference

Probability theory goes from a known distribution to the probability of each event. **Statistical inference** goes the opposite way, from observed data to the unknown distribution that produced them. Two results connect both directions. As the sample grows, its average approaches the expected value (see [12 Law of Large Numbers](12-law-of-large-numbers.md)), and the fluctuations around that value are approximately normal (see [13 Central Limit Theorem](13-central-limit-theorem.md)).

## 15.1 The Problem of Statistics

The goal is to **estimate the theoretical distribution $F$ of a random variable $X$ from a sample**.

**Example (weight).** Let $X$ be the weight of an individual in a population. What is the probability that it falls in an arbitrary interval $(a, b]$?

It is enough to know, for every $x > 0$, the probability that the weight of a random individual is at most $x$. This is the distribution function

$$
F(x) := P(X \le x)
$$

and it gives the probability of any interval by subtraction (see [6 Distribution Functions](06-distribution-functions.md)).

$$
P(a < X \le b) = F(b) - F(a)
$$

In practice $F$ is unknown, because we cannot weigh the whole population. We weigh only a part of it, the **sample**, and estimate $F$ from those data.

$$
\text{Sample of } X \xrightarrow{\text{Statistical inference}} F
$$

The sample must be **representative**, so it must reflect the composition of the population. A sample of only athletes would give a wrong $F$.

> [!NOTE]
> **Key idea**
>
> $F$ answers every probability question about $X$, and statistical inference estimates it from a representative sample.

## 15.2 The Family of Candidate Distributions

In principle, $X$ can have infinitely many theoretical distributions. Before looking at the sample, we decide which ones to consider.

**Definition (family of candidates).** The family $\mathcal{F}$ is the set of theoretical distributions that could be the true distribution of the population. It reflects our **prior knowledge** of the phenomenon, so the more we know, the smaller it is.

- **Very broad knowledge.** $\mathcal{F} = \lbrace F_1, F_2 \rbrace$, and we only choose between two distributions.
- **Partial knowledge.** We know the form of $F$ but not its **parameters**. If weight is normal, then $\mathcal{F} = \lbrace N(\mu, \sigma^2) : \mu \in \mathbb{R}, \sigma > 0 \rbrace$, and we only need to estimate $\mu$ and $\sigma^2$. This particular case of statistical inference is called **parameter estimation**.
- **Total ignorance.** $\mathcal{F}$ is the set of all one-dimensional distributions.

> [!NOTE]
> **Key idea**
>
> Prior knowledge sets the family $\mathcal{F}$, and the sample guides the choice inside it.

## 15.3 Parameter Space

In parameter estimation, each candidate distribution is identified by the value of a parameter $\theta$, which can have one or more dimensions.

**Definition (parameter space).** The **parameter space** $\Theta \subseteq \mathbb{R}^k$ is the set of all possible values of the parameter $\theta$. The family of candidates is then

$$
\mathcal{F} = \lbrace F_\theta \mid \theta \in \Theta \subseteq \mathbb{R}^k \rbrace
$$

**Example (normal weight).** The parameter is $\theta = (\mu, \sigma^2)$, so $k = 2$. The mean can be any real number and the variance must be positive, so $\Theta = \mathbb{R} \times (0, \infty)$.

> [!NOTE]
> **Key idea**
>
> Each $\theta \in \Theta$ gives one distribution $F_\theta$, so estimating $F$ reduces to estimating the $k$ numbers in $\theta$.

## 15.4 Random Sample

**Definition (random sample).** A **random sample** of size $n$ consists of $n$ random variables $X_1, X_2, \dots, X_n$ with common distribution $F_\theta$. A **realization** of the random sample is a vector $(x_1, x_2, \dots, x_n)$ of $n$ real numbers.

**Example (weight).** We select $n$ individuals from the population.

- **Before weighing them**, $X_1, X_2, \dots, X_n$ are the potential weights of the $n$ individuals, each with distribution $F$.
- **After weighing them**, $(x_1, x_2, \dots, x_n)$ are the observed weights.

Technically, if $\Omega$ is the sample space, each $X_i$ is a function and each $x_i$ is its value at the outcome $\omega \in \Omega$ that is fixed when the experiment is performed (see [7 Random Variables](07-random-variables.md)).

$$
X_i : \Omega \to \mathbb{R}_{>0} \qquad \text{while} \qquad x_i = X_i(\omega)
$$

> [!NOTE]
> **Key idea**
>
> Uppercase $X_i$ is random and lowercase $x_i$ is a number. The data are one realization of the random sample.

## 15.5 Distribution of the Sample

**Definition (distribution of the sample).** The **distribution of the sample** $X_1, X_2, \dots, X_n$ is the joint distribution of these random variables (see [8 Multivariable Distributions](08-multivariable-distributions.md)). In general, it depends on the procedure that selects the sample.

> [!WARNING]
> **Not the sampling distribution**
>
> In English, "sampling distribution" usually means the distribution of a quantity calculated from the sample, such as the sample mean $\bar{X}_n$. Here we mean the joint distribution of the whole sample.

## 15.6 Simple Random Sample

**Definition (simple random sample).** A **simple random sample** of size $n$ is a random sample $X_1, X_2, \dots, X_n$ where the random variables are independent and identically distributed (i.i.d.).

The distribution of the sample is then a product.

$$
F_{X_1, X_2, \dots, X_n}(x_1, x_2, \dots, x_n) = \prod_{i=1}^{n} F_{X_i}(x_i) = \prod_{i=1}^{n} F_\theta(x_i)
$$

- **The first equality** uses independence, which turns the joint distribution into the product of the marginals.
- **The second equality** uses that all the variables have the same distribution $F_\theta$, which belongs to the parametric family $\mathcal{F}$.

**Not every random sample is simple.** If we sample a discrete variable **without replacement**, the first draw changes what is left for the second one, so the variables are not independent.

$$
P(X_2 = x_2 \mid X_1 = x_1) \ne P(X_2 = x_2)
$$

**Example (balls).** We draw two balls without replacement from an urn with balls numbered $1$, $2$ and $3$. Before any draw, $P(X_2 = 1) = \frac{1}{3}$. If the first ball is the $1$, it cannot appear again, so $P(X_2 = 1 \mid X_1 = 1) = 0$. The two variables have the same distribution, but they are not independent.

In these cases, the selection procedure determines the distribution of the sample. For simplicity, from here on we use only simple random samples.

> [!WARNING]
> **Two meanings of simple random sample**
>
> In survey sampling, "simple random sample" usually means a sample drawn without replacement where every group of $n$ individuals is equally likely. Here it always means i.i.d. variables.

> [!NOTE]
> **Key idea**
>
> In a simple random sample, $F_\theta$ determines the distribution of the whole sample, so the only unknown is $\theta$.

