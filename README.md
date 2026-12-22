# Bayesian A/B Testing on Cookie Cats

**한국어** · [English](README_EN.md)

## Overview

베이지안 통계를 공부하면서 Posterior와 Posterior Predictive가 어떻게 다른지 실제 A/B 테스트 데이터로 확인해 보고 싶었다.

모바일 게임 Cookie Cats에서는 특정 레벨에 도달하면 다음 레벨로 넘어가기 전에 기다려야 하는 구간이 있다. 이 구간을 Gate라고 한다. 첫 번째 Gate를 레벨 30에 둔 버전과 레벨 40으로 옮긴 버전에서 이용자들이 설치 7일 뒤에 얼마나 돌아왔는지 비교했다.

먼저 두 버전에서 각각 이용자가 돌아올 확률을 추정했다. 그다음 이 확률을 이용해 각 버전에 신규 이용자가 1만 명씩 들어오면 실제로 몇 명이 돌아올지 시뮬레이션했다.

[실습 노트북](notebooks/bayesian_ab_test.ipynb) · [원본 데이터](data/cookie_cats.csv) · [분석 결과](results/comparison.csv)

## 1. Day 7 Retention

이용자 90,189명의 데이터에서 설치 7일 뒤에 다시 게임을 했는지를 나타내는 `retention_7`을 기준으로 재방문율을 계산했다.

| 버전 | 이용자 수 | 7일 뒤 재방문자 수 | 재방문율 |
| --- | ---: | ---: | ---: |
| `gate_30` | 44,700명 | 8,502명 | 19.02% |
| `gate_40` | 45,489명 | 8,279명 | 18.20% |

관측된 재방문율은 `gate_30`이 약 0.82%p 높았다. 각 그룹의 재방문 확률을 어느 범위로 추정할 수 있는지 알아보기 위해 Posterior를 구했다.

## 2. Posterior

한 사람이 7일 뒤에 돌아오면 1, 돌아오지 않으면 0으로 두고 Bernoulli 분포를 사용했다. 두 그룹의 재방문 확률에 독립적으로 Beta(1, 1) Prior를 두었다. 이때 이용자 n명 중 k명이 돌아오면 Posterior는 Beta(1 + k, 1 + n − k)가 된다.

예를 들어 `gate_30`에서는 8,502명이 돌아왔고 36,198명이 돌아오지 않았다. 따라서 Posterior는 Beta(8503, 36199)가 된다. 같은 방식으로 `gate_40`에서는 Beta(8280, 37211)을 얻었다.

![두 버전의 7일차 재방문 확률에 대한 Posterior](figures/posterior_retention.png)

각 분포에서 재방문 확률을 하나씩 뽑아 `gate_30`에서 `gate_40`의 값을 뺐다. 10만 번 반복한 결과, **`gate_30`의 재방문 확률이 더 높은 경우가 약 99.9%**였다. [두 확률의 차이](figures/posterior_difference.png)는 평균 0.82%p였고, 95% Credible Interval은 0.31~1.33%p였다.

## 3. Posterior Predictive

재방문 확률이 19%라고 해도 1만 명 중 매번 정확히 1,900명이 돌아오지는 않는다. 그래서 앞에서 뽑은 확률을 이용해 각 그룹에서 1만 명 중 몇 명이 돌아올지 Binomial 분포에서 한 번씩 뽑았다. 신규 이용자도 기존 이용자와 같은 조건에서 게임을 한다고 가정했다.

![그룹별 신규 이용자 1만 명 중 7일 뒤 돌아온 인원 차이](figures/posterior_predictive.png)

`gate_30`에서 평균 82명이 더 돌아왔다. 재방문자 수 차이의 95% 예측구간은 −37명에서 201명이었다. 그래프에서 0 왼쪽은 `gate_40`에서 더 많이 돌아온 경우다. **`gate_30`에서 실제 재방문자 수가 더 많을 확률은 약 91.1%**였다.

재방문 확률을 비교했을 때의 99.9%와 재방문자 수를 비교했을 때의 91.1%가 다른 이유가 여기에 있다. Posterior Predictive에는 재방문 확률 자체의 불확실성에 더해, 같은 확률에서도 실제로 돌아오는 인원이 매번 달라질 수 있다는 점까지 반영된다.

## Run

저장소 최상위 폴더에서 아래 명령을 실행한 뒤 [노트북](notebooks/bayesian_ab_test.ipynb)의 셀을 순서대로 실행한다.

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

데이터는 저장소에 포함되어 있다. 난수 시드는 42로 고정했고, 실행 결과는 `results/comparison.csv`에 저장된다.
