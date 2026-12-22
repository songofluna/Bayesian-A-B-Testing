# Bayesian A/B Testing on Cookie Cats

[한국어](README.md) · **English**

## Overview

I used a real A/B test from the mobile game Cookie Cats to understand the difference between a posterior distribution and a posterior predictive distribution.

In Cookie Cats, players who reach a gate have to wait before moving on. The original version placed the first gate at level 30. The experiment moved it to level 40.

I first estimated the probability that a player would return seven days after installing the game in each version. I then used those estimates to simulate how many players would return if 10,000 new players joined each group.

[Notebook](notebooks/bayesian_ab_test.ipynb) · [Data](data/cookie_cats.csv) · [Results](results/comparison.csv)

## 1. Day 7 Retention

The data cover 90,189 players. I used `retention_7` to count how many played again seven days after installation.

| Version | Players | Returned on day 7 | Retention |
| --- | ---: | ---: | ---: |
| `gate_30` | 44,700 | 8,502 | 19.02% |
| `gate_40` | 45,489 | 8,279 | 18.20% |

Observed retention was 0.82 percentage points higher in `gate_30`. I estimated a posterior distribution for each group to see how much uncertainty remained about the two retention probabilities.

## 2. Posterior

I modeled each player's return as a Bernoulli outcome and assigned independent Beta(1, 1) priors to the two retention probabilities. If k out of n players return, the posterior is Beta(1 + k, 1 + n − k).

In `gate_30`, 8,502 players returned and 36,198 did not. This gives a Beta(8503, 36199) posterior. The same calculation gives Beta(8280, 37211) for `gate_40`.

![Posterior distributions of day 7 retention probabilities](figures/posterior_retention.png)

I drew one probability from each posterior and subtracted the `gate_40` draw from the `gate_30` draw. Across 100,000 pairs, **`gate_30` had the higher retention probability in 99.9% of draws**. The [difference](figures/posterior_difference.png) averaged 0.82 percentage points, with a 95% credible interval of 0.31 to 1.33 percentage points.

## 3. Posterior Predictive

Even if the probability of returning is 19%, the number of returning players in a group of 10,000 will vary around 1,900. For each pair of probabilities, I drew a return count for each group from a binomial distribution with 10,000 trials. I assumed the new players would play under the same conditions as the original groups.

![Difference in the number of returning players for 10,000 new players per group](figures/posterior_predictive.png)

On average, 82 more players returned in `gate_30`. The 95% predictive interval for the difference ranged from −37 to +201 players. The bars to the left of zero show simulations in which more players returned in `gate_40`. **The probability of more players returning in `gate_30` was 91.1%.**

The posterior comparison put `gate_30` ahead 99.9% of the time. The predictive probability fell to 91.1% because the simulation also accounted for how much the number of returning players can vary at a given retention probability.

## Run

Run these commands from the repository root, then open the [notebook](notebooks/bayesian_ab_test.ipynb) and run the cells in order.

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

The repository includes the dataset. The notebook uses seed 42 and writes the results to `results/comparison.csv`.
