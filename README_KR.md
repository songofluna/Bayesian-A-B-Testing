<p align="center">
  <a href="README.md">English</a> |
  <b>한국어</b>
</p>

# Bayesian A/B Testing
### Cookie Cats 7-Day Retention Analysis

<p align="center">
  <b>Python · Bayesian Inference · A/B Testing · Beta–Bernoulli · Posterior Distribution · Monte Carlo · Posterior Predictive</b>
</p>

## Overview

이 프로젝트에서는 모바일 게임 **Cookie Cats**의 실제 A/B test 데이터를 이용하여 7-day retention을 Bayesian inference로 분석했다.

Cookie Cats에는 일정 level에서 다음 구간으로 진행하기 전에 기다려야 하는 `gate`가 존재한다.

기존 version에서는 첫 번째 gate가 level 30에 있었고, 실험 version에서는 이를 level 40으로 이동시켰다.

이 프로젝트에서 확인하고자 한 질문은 다음과 같다.

> **첫 번째 gate를 level 30에서 level 40으로 이동시키면 플레이어가 7일 뒤 게임에 다시 돌아올 확률이 달라지는가?**

Dataset에는 총 90,189명의 사용자가 포함되어 있으며, 각 사용자가 설치 후 1일 및 7일 뒤에 다시 게임을 플레이했는지가 기록되어 있다.

본 프로젝트에서는 `retention_7`에 초점을 두었다.

단순히 두 그룹에서 관측된 retention rate만 비교하는 대신,

```math
\theta_{30}
\quad \text{and} \quad
\theta_{40}
```

를 각각 두 version의 **실제 7-day retention probability**로 정의하고 Bayesian posterior를 계산했다.

분석은 다음 네 단계로 진행했다.

| Stage | Analysis | Purpose |
|---|---|---|
| 1 | Observed retention rates | 실제 A/B test에서 관측된 차이 확인 |
| 2 | Beta–Bernoulli posterior | 각 실제 retention probability의 불확실성 추론 |
| 3 | Monte Carlo comparison | $P(\theta_{30} > \theta_{40} \mid D)$ 및 차이의 posterior 계산 |
| 4 | Posterior predictive simulation | 확률 차이를 미래 retained-user 수 차이로 변환 |

---

## 1. Dataset

Dataset은 다음 변수로 구성되어 있다.

```text
userid
version
sum_gamerounds
retention_1
retention_7
```

A/B test의 두 그룹은 다음과 같다.

```text
gate_30 → 첫 번째 gate가 level 30
gate_40 → 첫 번째 gate가 level 40
```

`retention_7`은

```text
True  → 설치 7일 후 다시 게임을 플레이함
False → 설치 7일 후 다시 플레이하지 않음
```

을 의미한다.

두 그룹의 사용자 수와 관측된 7-day retention은 다음과 같았다.

| Version | Users | 7일 후 복귀한 사용자 | Observed Retention |
|---|---:|---:|---:|
| gate_30 | 44,700 | 8,502 | 19.02% |
| gate_40 | 45,489 | 8,279 | 18.20% |

따라서 표본에서 관측된 차이는 약

```math
19.02\% - 18.20\%
=
0.82 \text{ percentage points}
```

였다.

하지만 이 두 값은 이번 표본에서 계산된 통계량이다.

실제로 알고 싶은 대상은

```math
\theta_{30}
=
P(\text{7-day return} \mid \text{gate 30})
```

과

```math
\theta_{40}
=
P(\text{7-day return} \mid \text{gate 40})
```

이라는 미지의 underlying retention probability이다.

---

## 2. Bayesian Model

각 사용자의 7-day retention은 성공 또는 실패의 두 결과를 가지므로 Bernoulli distribution으로 모델링했다.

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

Prior는 두 그룹 모두 독립적인 uniform Beta prior를 사용했다.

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

일반적으로

```math
\theta
\sim
\mathrm{Beta}(\alpha,\beta)
```

이고 $n$번의 Bernoulli observation에서 $k$번의 success가 관측되었다면 posterior는

```math
\theta \mid D
\sim
\mathrm{Beta}
(
\alpha+k,\,
\beta+n-k
)
```

가 된다.

따라서 실제 Cookie Cats 데이터에서는

```math
\theta_{30} \mid D
\sim
\mathrm{Beta}(8503,36199)
```

그리고

```math
\theta_{40} \mid D
\sim
\mathrm{Beta}(8280,37211)
```

을 얻었다.

---

## 3. Posterior Retention Probabilities

두 그룹의 posterior distribution은 다음과 같다.

<p align="center">
  <img src="figures/posterior_retention.png" width="850">
</p>

Posterior summary는 다음과 같다.

| Version | Posterior Mean | 95% Credible Interval |
|---|---:|---:|
| gate_30 | 19.02% | [18.66%, 19.39%] |
| gate_40 | 18.20% | [17.85%, 18.56%] |

두 그룹 모두 4만 명 이상의 사용자를 포함하기 때문에 posterior distribution은 비교적 좁은 범위에 집중되어 있다.

예를 들어 `gate_30`의 95% credible interval은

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
0.95
```

라는 의미다.

즉 선택한 prior, model, 그리고 관측된 데이터를 조건으로 했을 때 `gate_30`의 실제 7-day retention probability가 이 범위에 있을 posterior probability가 약 95%라는 뜻이다.

이 구간은 미래 사용자 수의 변동이 아니라 underlying retention probability 자체에 대한 불확실성을 나타낸다.

---

## 4. Monte Carlo Comparison

두 retention probability를 직접 비교하기 위해 각 posterior에서 100,000개의 sample을 생성했다.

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

각 sample pair에 대해

```math
\theta_{30}^{(s)}
>
\theta_{40}^{(s)}
```

인지 확인했다.

Posterior probability는 indicator function의 Monte Carlo average로 계산했다.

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

결과는

```text
P(theta_30 > theta_40 | data)
≈ 0.99903
```

으로 약

```math
99.9\%
```

였다.

즉 현재 model과 prior, 관측 데이터를 조건으로 했을 때

> `gate_30`의 실제 7-day retention probability가 `gate_40`보다 높을 posterior probability가 약 99.9%

라는 결과를 얻었다.

Monte Carlo standard error는

```text
MCSE ≈ 0.000098
```

이었다.

이 MCSE는 posterior uncertainty가 아니라, 유한한 Monte Carlo sample을 사용하여 `0.99903`이라는 값을 근사한 데서 발생하는 계산 오차를 나타낸다.

---

## 5. Posterior Distribution of the Difference

두 그룹 사이의 효과 크기를 직접 확인하기 위해

```math
\Delta
=
\theta_{30}
-
\theta_{40}
```

를 정의했다.

각 Monte Carlo sample에 대해

```python
delta_samples = (
    theta_30_samples
    - theta_40_samples
)
```

를 계산했다.

Posterior distribution은 다음과 같다.

<p align="center">
  <img src="figures/posterior_difference.png" width="850">
</p>

Posterior mean difference는

```math
E[\Delta \mid D]
\approx
0.00822
```

였으며, percentage point로 표현하면 약

```math
+0.82 \text{ percentage points}
```

이다.

95% credible interval은

```math
[0.00312,\;0.01330]
```

으로,

```math
[+0.31,\;+1.33]
\text{ percentage points}
```

에 해당한다.

따라서 `gate_30`의 underlying 7-day retention probability가 더 높을 가능성이 매우 크면서도, 실제 차이의 크기에는 여전히 불확실성이 존재한다.

---

## 6. Posterior Predictive Simulation

Posterior comparison은 underlying probability에 대한 질문에 답한다.

하지만 실제 서비스에서는 다음과 같은 질문도 가능하다.

> **앞으로 각 version에 신규 사용자 10,000명이 들어온다면 실제로 gate_30에서 몇 명 정도가 더 7일 뒤 돌아오게 될까?**

설령

```math
\theta_{30}
>
\theta_{40}
```

라고 하더라도 미래의 관측 사용자 수 자체는 random하다.

따라서 각 posterior sample에 대해

```math
R_{30}^{(s)}
\sim
\mathrm{Binomial}
(
10000,\theta_{30}^{(s)}
)
```

과

```math
R_{40}^{(s)}
\sim
\mathrm{Binomial}
(
10000,\theta_{40}^{(s)}
)
```

을 생성했다.

그 후

```math
R_{30}^{(s)}
-
R_{40}^{(s)}
```

의 predictive distribution을 계산했다.

<p align="center">
  <img src="figures/posterior_predictive.png" width="850">
</p>

결과는 다음과 같았다.

| Quantity | Result |
|---|---:|
| Expected retained-user difference | +82 users |
| 95% predictive interval | [-37, +201] users |
| $P(R_{30} > R_{40} \mid D)$ | 91.1% |

Underlying probability에 대해서는

```math
P(\theta_{30} > \theta_{40} \mid D)
\approx
99.9\%
```

라는 결과를 얻었다.

하지만 미래의 신규 사용자 10,000명씩을 실제로 관측했을 때 `gate_30`에서 더 많은 사용자가 돌아올 probability는 약

```math
91.1\%
```

였다.

두 값이 다른 이유는 posterior predictive distribution에는

```text
underlying parameter uncertainty
+
future observation의 random variation
```

이 모두 포함되기 때문이다.

---

## 7. Results Summary

전체 결과를 정리하면 다음과 같다.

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

이번 분석에서는 단순히 두 sample proportion을 비교하는 데서 끝내지 않고 세 가지 질문을 분리했다.

```text
Observed Data
    ↓
이번 A/B test에서는 어떤 결과가 관측되었는가?

Posterior Inference
    ↓
실제 retention probability는 어느 범위에 있을 가능성이 높은가?

Posterior Predictive
    ↓
새로운 사용자 집단에서는 실제로 어떤 결과가 나타날 수 있는가?
```

---

## 8. Discussion

실제 A/B test 데이터에서는 `gate_30`의 7-day retention이 `gate_40`보다 높게 관측되었다.

Bayesian posterior에서도

```math
\theta_{30}
>
\theta_{40}
```

인 영역에 거의 모든 posterior probability가 놓였다.

다만 posterior mean difference는 약 0.82 percentage points로, 방향에 대한 불확실성보다 효과 크기에 대한 불확실성이 상대적으로 더 남아 있었다.

또한 posterior predictive simulation에서는 미래에 동일한 크기의 experiment를 반복할 경우 sampling variation 때문에 관측된 결과가 반대로 나타날 가능성도 존재했다.

따라서

```text
실제 underlying probability가 어느 쪽이 높은가?
```

와

```text
미래의 한 번의 experiment에서 어느 쪽의 관측값이 더 높을 것인가?
```

는 서로 다른 질문이라는 점을 확인할 수 있었다.

---

## 9. What I Learned

이번 프로젝트에서는 Bayesian inference의 기본 개념을 실제 A/B test 문제와 연결하는 데 초점을 두었다.

단순히 Beta–Bernoulli 공식을 계산하는 것에서 끝내지 않고, 같은 데이터를 이용해 observed data에서 posterior inference, 그리고 future prediction까지 연결했다.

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

직접 확인한 내용은 다음과 같다.

- population parameter와 observed sample proportion의 차이
- binary retention data를 Bernoulli likelihood로 표현하는 방법
- Beta prior와 Beta–Bernoulli conjugacy
- posterior mean과 credible interval의 해석
- posterior distribution에서 sample을 생성하는 방법
- Monte Carlo average를 이용한 posterior probability 계산
- indicator function을 이용한 $P(\theta_{30} > \theta_{40} \mid D)$ 추정
- Monte Carlo standard error와 posterior uncertainty의 차이
- 두 parameter 차이의 posterior distribution 구성
- percentage와 percentage point의 차이
- Binomial distribution을 이용한 posterior predictive simulation
- parameter uncertainty와 future sampling variation의 차이
- probability difference를 실제 retained-user 수 차이로 해석하는 방법

특히 가장 중요하게 확인한 차이는

```math
P(\theta_{30} > \theta_{40} \mid D)
```

와

```math
P(R_{30} > R_{40} \mid D)
```

였다.

첫 번째는 underlying retention probability 자체를 비교한다.

두 번째는 새로운 finite sample의 사용자를 실제로 관측했을 때 어느 그룹의 retained-user 수가 더 많을지를 나타낸다.

---

## 10. Limitations and Future Work

이번 프로젝트에서는 Bayesian inference와 Monte Carlo의 기본 원리를 확인하는 데 초점을 두기 위해 단순한 Beta–Bernoulli model을 사용했다.

추가로 확장할 수 있는 내용은 다음과 같다.

- prior sensitivity analysis
- frequentist A/B test와 결과 비교
- `retention_1` 추가 분석
- 사용자별 heterogeneous behavior를 고려한 model
- `sum_gamerounds` 등 gameplay variable 활용
- retained user의 business value를 포함한 decision analysis
- direct posterior sampling이 불가능한 문제에서의 일반적인 Bayesian computation

Rejection sampling, importance sampling, self-normalized importance sampling은 exact posterior를 쉽게 계산할 수 있는 이번 model에 억지로 추가하지 않고 별도의 Bayesian computation project에서 다루기로 했다.

---

## Final Result

| Question | Bayesian Result |
|---|---:|
| 어느 version의 underlying 7-day retention probability가 더 높은가? | $P(\theta_{30} > \theta_{40} \mid D) \approx 99.9\%$ |
| Posterior mean difference는 얼마인가? | +0.82 percentage points |
| 실제 probability 차이의 plausible range는? | 95% CrI: [+0.31, +1.33] percentage points |
| 미래 사용자 10,000명씩에서 예상되는 retained-user 차이는? | +82 users |
| 미래 한 번의 experiment에서 관측 순서가 뒤집힐 수 있는가? | Yes |
| 그 미래 experiment에서 gate_30이 더 많은 retained user를 만들 probability는? | 91.1% |