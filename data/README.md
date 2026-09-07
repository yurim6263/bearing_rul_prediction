# Data

이 프로젝트는 다음 로컬 데이터 파일을 사용합니다.

| 파일 | 행 수 | 컬럼 |
|---|---:|---|
| `raw/bearing_train_final.csv` | 27,000 | `Sensor_1`–`Sensor_4`, `RUL` |
| `raw/bearing_test_question.csv` | 3,000 | `Sensor_1`–`Sensor_4` |

데이터의 공개 및 재배포 가능 여부가 확인되지 않았으므로 `raw/` 디렉터리는 `.gitignore`에 포함되어 GitHub에 업로드되지 않습니다.

노트북을 전체 재실행하려면 위 두 파일을 `data/raw/`에 배치한 뒤 `notebooks/bearing_rul_analysis.ipynb`를 실행하세요.

데이터를 외부에 공개하기 전에는 반드시 원 출처의 라이선스와 재배포 조건을 확인해야 합니다.
