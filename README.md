<p align="center">
  <b>English</b> |
  <a href="README_KR.md">한국어</a>
</p>

# Bayesian A/B Testing
### Cookie Cats 7-Day Retention Analysis

<p align="center">
  <b>Python · Bayesian Inference · A/B Testing · Beta–Bernoulli · Posterior Distribution · Monte Carlo · Posterior Predictive</b>
</p>

## Overview

This project analyzes a real A/B test from the mobile game **Cookie Cats** using Bayesian inference.

The game originally placed its first progression gate at level 30. In the experiment, some users kept the original `gate_30` version, while others received a modified version where the gate was moved to level 40.

The main question of the project is:

> **Does moving the first gate from level 30 to level 40 change the probability that a player returns to the game seven days later?**

The dataset contains 90,189 users and records whether each user returned one day and seven days after installation.

For this project, I focused on `retention_7`.

Instead of comparing only the observed retention percentages, I modeled the unknown true retention probabilities

```math
\theta_{30}
\quad \text{and} \quad
\theta_{40}
```

for the two versions.

The analysis was conducted in four stages.

| Stage | Analysis | Purpose |
|---|---|---|
| 1 | Observed retention rates | Compare the raw A/B test results |
| 2 | Beta–Bernoulli posterior | Quantify uncertainty in each true retention probability |
| 3 | Monte Carlo comparison | Estimate $P(\theta_{30} > \theta_{40} \mid D)$ and the posterior difference |
| 4 | Posterior predictive simulation | Translate the probability difference into future retained-user counts |

---

## 1. Dataset

The dataset contains the following columns:

```text
userid
version
sum_gamerounds
retention_1
retention_7
```

The two experimental groups are:

```text
gate_30 → first gate at level 30
gate_40 → first gate at level 40
```

For `retention_7`,

```text
True  → the player returned seven days after installation
False → the player did not return
```

The number of users and observed 7-day retention rates were:

| Version | Users | Returned after 7 days | Observed Retention |
|---|---:|---:|---:|
| gate_30 | 44,700 | 8,502 | 19.02% |
| gate_40 | 45,489 | 8,279 | 18.20% |

The observed difference was therefore approximately

```math
19.02\% - 18.20\%
=
0.82 \text{ percentage points}.
```

However, these percentages are sample statistics.

The quantities of interest are the underlying retention probabilities

```math
\theta_{30}
=
P(\text{7-day return} \mid \text{gate 30})
```

and

```math
\theta_{40}
=
P(\text{7-day return} \mid \text{gate 40}).
```

---

## 2. Bayesian Model

For each user, 7-day retention is binary.

Therefore, I modeled each observation using a Bernoulli distribution.

```math
X_i^{(30)} \mid \theta_{30}
\sim
\mathrm{Bernoulli}(\theta_{30})
```

```math
X_i^{(40)} \mid \theta_{40}
\sim
\mathrm{Bernoulli}(\theta_{40})
```

I used independent uniform Beta priors:

```math
\theta_{30}
\sim
\mathrm{Beta}(1,1)
```

```math
\theta_{40}
\sim
\mathrm{Beta}(1,1).
```

For a Beta prior

```math
\theta \sim \mathrm{Beta}(\alpha,\beta)
```

and Bernoulli data containing $k$ successes among $n$ observations,

```math
\theta \mid D
\sim
\mathrm{Beta}
(
\alpha+k,\,
\beta+n-k
).
```

Applying this update to the two experimental groups gives

```math
\theta_{30} \mid D
\sim
\mathrm{Beta}(8503,36199)
```

and

```math
\theta_{40} \mid D
\sim
\mathrm{Beta}(8280,37211).
```

---

## 3. Posterior Retention Probabilities

The posterior distributions of the two retention probabilities are shown below.

<p align="center">
  <img src="figures/posterior_retention.png" width="850">
</p>

The posterior summaries were:

| Version | Posterior Mean | 95% Credible Interval |
|---|---:|---:|
| gate_30 | 19.02% | [18.66%, 19.39%] |
| gate_40 | 18.20% | [17.85%, 18.56%] |

The posterior distributions are concentrated because each group contains more than 40,000 users.

The 95% credible interval for `gate_30`, for example, means that under the specified model, prior, and observed data,

```math
P(
0.1866
\le
\theta_{30}
\le
0.1939
\mid D
)
\approx
0.95.
```

This interval describes uncertainty about the underlying retention probability, not the variability of future player counts.

---

## 4. Monte Carlo Comparison

To directly compare the two unknown retention probabilities, I generated posterior samples.

```python
theta_30_samples = rng.beta(
    alpha_30_post,
    beta_30_post,
    size=100_000
)

theta_40_samples = rng.beta(
    alpha_40_post,
    beta_40_post,
    size=100_000
)
```

For each pair of samples, I checked whether

```math
\theta_{30}^{(s)}
>
\theta_{40}^{(s)}.
```

The posterior probability was estimated by the Monte Carlo average

```math
\hat{p}
=
\frac{1}{S}
\sum_{s=1}^{S}
\mathbf{1}
\left\{
\theta_{30}^{(s)}
>
\theta_{40}^{(s)}
\right\}.
```

The result was

```text
P(theta_30 > theta_40 | data)
≈ 0.99903
```

or approximately

```math
99.9\%.
```

The Monte Carlo standard error was

```text
MCSE ≈ 0.000098
```

which is small relative to the estimated probability.

This MCSE describes the numerical variability caused by using a finite number of Monte Carlo samples.

It is different from the posterior uncertainty in the retention probabilities themselves.

---

## 5. Posterior Distribution of the Difference

To measure the size of the effect, I defined

```math
\Delta
=
\theta_{30}
-
\theta_{40}.
```

For every Monte Carlo sample,

```python
delta_samples = (
    theta_30_samples
    - theta_40_samples
)
```

was calculated.

The posterior distribution is shown below.

<p align="center">
  <img src="figures/posterior_difference.png" width="850">
</p>

The posterior mean difference was

```math
E[\Delta \mid D]
\approx
0.00822,
```

which corresponds to approximately

```math
+0.82 \text{ percentage points}.
```

The 95% credible interval was

```math
[0.00312,\;0.01330],
```

or

```math
[+0.31,\;+1.33]
\text{ percentage points}.
```

Therefore, the posterior suggests that `gate_30` has the higher underlying 7-day retention probability, while also quantifying uncertainty about the magnitude of the difference.

---

## 6. Posterior Predictive Simulation

The posterior comparison answers a question about the underlying probabilities.

A different practical question is:

> **If 10,000 new users were assigned to each version, how many more retained users would gate_30 actually produce?**

Even if

```math
\theta_{30} > \theta_{40},
```

future observed counts remain random.

For each posterior draw, I simulated

```math
R_{30}^{(s)}
\sim
\mathrm{Binomial}
(
10000,\theta_{30}^{(s)}
)
```

and

```math
R_{40}^{(s)}
\sim
\mathrm{Binomial}
(
10000,\theta_{40}^{(s)}
).
```

The predictive difference was then

```math
R_{30}^{(s)}
-
R_{40}^{(s)}.
```

<p align="center">
  <img src="figures/posterior_predictive.png" width="850">
</p>

The results were:

| Quantity | Result |
|---|---:|
| Expected retained-user difference | +82 users |
| 95% predictive interval | [-37, +201] users |
| $P(R_{30} > R_{40} \mid D)$ | 91.1% |

The posterior probability that the underlying retention probability is higher for `gate_30` was approximately 99.9%.

However, the probability that `gate_30` would actually produce more retained users in one new experiment of 10,000 users per group was approximately 91.1%.

These probabilities differ because the posterior predictive distribution includes both:

```text
uncertainty about the true retention probabilities
+
random variation in future player outcomes
```

---

## 7. Results Summary

The complete results are summarized below.

| Quantity | Result |
|---|---:|
| Observed retention, gate_30 | 19.02% |
| Observed retention, gate_40 | 18.20% |
| Posterior mean difference | +0.82 percentage points |
| 95% credible interval for difference | [+0.31, +1.33] percentage points |
| $P(\theta_{30} > \theta_{40} \mid D)$ | 99.9% |
| Monte Carlo SE | 0.000098 |
| Expected difference for 10,000 future users | +82 users |
| 95% predictive interval | [-37, +201] users |
| $P(R_{30} > R_{40} \mid D)$ | 91.1% |

The observed A/B test difference was therefore not treated as a fixed truth.

Instead, the analysis separated three different questions:

```text
Observed data
    ↓
What happened in this experiment?

Posterior inference
    ↓
What are the likely underlying retention probabilities?

Posterior predictive simulation
    ↓
What could happen in a new group of players?
```

---

## 8. Discussion

The observed data showed higher 7-day retention for `gate_30`.

The Bayesian posterior analysis also placed almost all posterior probability on

```math
\theta_{30}
>
\theta_{40}.
```

However, the estimated magnitude of the effect was relatively small, with a posterior mean difference of approximately 0.82 percentage points.

The posterior predictive experiment illustrates why a high posterior probability for the underlying effect does not imply that every future experiment will show the same ordering.

Future retained-user counts contain additional sampling variability.

This distinction was one of the main motivations for using both posterior inference and posterior predictive simulation in the same analysis.

---

## 9. What I Learned

This project focused on connecting the basic concepts of Bayesian inference to a real A/B test.

Instead of treating Bayesian formulas as isolated calculations, I used the same dataset to move from observed data to posterior inference and finally to future prediction.

```text
Observed A/B Test
        ↓
Bernoulli Likelihood
        ↓
Beta Posterior
        ↓
Posterior Sampling
        ↓
Monte Carlo Comparison
        ↓
Posterior Predictive Simulation
```

The main concepts and implementation details I explored were:

- distinguishing a population parameter from an observed sample proportion
- modeling binary retention data with a Bernoulli likelihood
- using a Beta prior and Beta–Bernoulli conjugacy
- interpreting posterior means and credible intervals
- drawing samples from a posterior distribution
- estimating posterior probabilities using Monte Carlo averages
- using an indicator function to estimate $P(\theta_{30} > \theta_{40} \mid D)$
- calculating Monte Carlo standard error
- constructing the posterior distribution of an effect size
- distinguishing percentage points from relative percentage change
- performing posterior predictive simulation with a Binomial model
- distinguishing posterior uncertainty from future sampling variability
- translating a probability difference into an expected difference in retained users

The most important distinction was between

```math
P(\theta_{30} > \theta_{40} \mid D)
```

and

```math
P(R_{30} > R_{40} \mid D).
```

The first compares the underlying retention probabilities.

The second asks what may actually happen in a new finite group of players.

---

## 10. Limitations and Future Work

This project intentionally used a simple Beta–Bernoulli model in order to focus on the fundamentals of Bayesian inference and Monte Carlo computation.

Possible extensions include:

- prior sensitivity analysis
- comparison with a frequentist A/B test
- analysis of `retention_1`
- modeling heterogeneous player behavior
- incorporating gameplay variables such as `sum_gamerounds`
- decision analysis using the business value of retained users
- implementing more general Bayesian computational methods when direct posterior sampling is unavailable

Rejection sampling, importance sampling, and self-normalized importance sampling were intentionally left for a separate computational project rather than being added artificially to a conjugate model with an exact posterior.

---

## Final Result

| Question | Bayesian Result |
|---|---:|
| Which version has the higher underlying 7-day retention probability? | $P(\theta_{30} > \theta_{40} \mid D) \approx 99.9\%$ |
| How large is the posterior mean difference? | +0.82 percentage points |
| Plausible range of the underlying difference | 95% CrI: [+0.31, +1.33] percentage points |
| Expected difference among 10,000 future users per group | +82 retained users |
| Could a future experiment still reverse the observed ordering? | Yes |
| Probability gate_30 produces more retained users in that future experiment | 91.1% |