# Bearing RUL Prediction

4개의 Bearing Sensor 시계열을 사용해 잔여 수명(Remaining Useful Life, RUL)을 예측하고, 시간 순서 검증을 통해 센서 기반 모델의 한계를 분석한 프로젝트입니다.

## 프로젝트 개요

- Train: 27,000 samples
- Test: 3,000 samples
- Sensors: 4
- Task: Bearing sensor 기반 RUL prediction
- Validation: Time-based split 및 Walk-forward validation

## 데이터

학습 데이터는 4개 센서와 RUL label로 구성되며, 테스트 데이터에는 4개 센서만 포함됩니다. 데이터 공개 가능 여부가 확인되지 않았기 때문에 `data/raw/`는 Git 추적 대상에서 제외했습니다. 데이터 배치 방법은 [`data/README.md`](data/README.md)를 참고하세요.

## Feature Engineering

각 센서마다 다음 4개 feature를 생성하여 총 16개 feature를 사용했습니다.

- Raw sensor value
- Rolling Mean
- Rolling STD
- Trend

RMS feature는 Rolling Mean과 0.99999 이상의 높은 상관관계를 보여 다중공선성과 중복 정보를 줄이기 위해 제외했습니다.

Rolling window 후보 50, 100, 200, 500을 동일한 XGBoost 및 walk-forward 조건에서 비교했으며, 최종적으로 **Rolling Window 50**을 선택했습니다.

## 모델 및 검증

센서 기반 모델은 다음 네 가지를 비교했습니다.

- Linear Regression
- RandomForest
- XGBoost
- MLP

센서 모델 중 **XGBoost**가 가장 우수했습니다. Window 50에서 XGBoost의 walk-forward mean RMSE는 약 **0.1049**였습니다.

Random split에서는 XGBoost가 `RMSE ≈ 0.0116`, `R² ≈ 0.998`을 기록했지만, time-based split에서는 `RMSE ≈ 0.2079`, `R² ≈ -15.01`로 성능이 크게 낮아졌습니다. 미래 열화 상태가 학습 데이터에 섞이는 random split의 낙관적 평가와 후기 열화 구간의 feature distribution shift를 확인한 결과입니다.

![Random split과 Time-based split의 실제값 대 예측값 비교](results/figures/random_vs_time_split.png)

*왼쪽(Random split)은 점이 대각선에 붙어 R² 0.998로 보이지만, 오른쪽(Time-based split)에서는 같은 모델이 후기 구간을 0.3~0.7로 크게 높게 예측합니다(R² −15.01). 같은 모델, 같은 데이터인데 검증 방식만 바꾼 결과입니다.*

## 핵심 발견

RUL label이 Time Index와 사실상 완전한 선형 관계(`R² ≈ 1.0`)를 가진다는 사실을 확인했습니다. 이 데이터에서는 센서 정보 없이 시간만 사용한 Linear Regression이 RUL을 사실상 완벽하게 설명합니다.

따라서 최종 RUL 모델은 **Time-only Linear Regression**으로 선정했습니다. 최종 Test RUL 예측은 약 **0.09997에서 0으로 감소**합니다.

## 주요 결과

| 항목 | 결과 |
|---|---:|
| Feature 수 | 16 |
| Best Rolling Window | 50 |
| Best Sensor Model | XGBoost |
| XGBoost Walk-forward Mean RMSE | 약 0.1049 |
| Final RUL Model | Time-only Linear Regression |
| Final Test Prediction | 약 0.09997 → 0 |

## 해석과 한계

센서 기반 XGBoost는 열화 상태와 센서 패턴을 분석하는 모델로는 유용하지만, 후기 구간에서 sensor–RUL 관계와 feature distribution이 변하기 때문에 관측되지 않은 미래 RUL 영역을 안정적으로 외삽하지 못했습니다.

또한 데이터가 여러 설비나 여러 고장 주기가 아니라 단일 Bearing trajectory로 구성되어 있어, 시간과 RUL의 관계를 일반적인 열화 법칙으로 해석하기 어렵습니다. Time-only 모델의 매우 높은 성능은 실제 센서 기반 예지보전 능력보다 이 데이터셋의 label 생성 구조를 반영할 가능성이 큽니다. 일반화를 평가하려면 여러 bearing, 다양한 운전 조건, 복수 고장 주기를 포함한 데이터가 필요합니다.

## 프로젝트 구조

```text
.
├── .gitignore
├── README.md
├── requirements.txt
├── notebooks/
│   └── bearing_rul_analysis.ipynb          # GitHub 공개용 정리본
├── data/
│   ├── README.md
│   └── raw/                                # 원본 데이터, Git 제외
│       ├── bearing_train_final.csv
│       └── bearing_test_question.csv
├── results/
│   ├── predictions/
│   │   ├── xgboost_test_prediction.csv
│   │   └── final_time_rul_prediction.csv
│   └── comparisons/
│       └── time_vs_sensor_prediction.csv
└── archive/                                # Git 제외
    ├── original/
    │   └── 2026-09-07.ipynb                # 변경하지 않은 원본 노트북
    ├── original_results/
    ├── notebooks/
    ├── legacy_data/
    ├── legacy_results/
    └── presentations/
```

## 실행 환경

```bash
pip install -r requirements.txt
```

공개용 노트북에는 기존 실행 결과와 그래프가 포함되어 있습니다. `data/raw/`에 두 CSV를 배치한 뒤 `notebooks/bearing_rul_analysis.ipynb`를 실행할 수 있습니다.

## 결과 파일

- `results/predictions/xgboost_test_prediction.csv`: Sensor-only XGBoost 예측
- `results/predictions/final_time_rul_prediction.csv`: 최종 Time-only RUL 예측
- `results/comparisons/time_vs_sensor_prediction.csv`: 두 모델의 테스트 예측 비교
