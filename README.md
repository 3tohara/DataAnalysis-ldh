저는 이동희입니다. 데이터분석프로젝트를 제작합니다

## 프로젝트: 선형회귀를 이용한 스타트업 후속 투자금 예측

시리즈A를 받은 스타트업은 다음 단계 투자(후속 투자, 시리즈B)로 얼마를 받을까?
Crunchbase 실제 투자 기록으로 초기 투자 금액(시드·엔젤·시리즈A)과 회사 상태를 이용해 후속 투자금을 선형회귀로 예측했습니다.

### 데이터
- 데이터명: StartUp Investments (Crunchbase), `investments_VC.csv`
- 출처: Kaggle https://www.kaggle.com/datasets/arindam235/startup-investments-crunchbase
- 원출처: Crunchbase (https://www.crunchbase.com), 2014년까지의 실제 투자 기록
- 크기: 49,438행 × 39열 → 전처리 후 2,887행

### 결과
| 모델 | 정보(X) | MAE | RMSE | R² |
|---|---|---|---|---|
| 단순회귀 | 시리즈A | 5.06 | 6.39 | 0.170 |
| 다중회귀 | 시드·엔젤·시리즈A·상태 | 5.04 | 6.38 | 0.171 |

회귀식: 후속 투자금(백만 달러) = 0.38 × 시리즈A + 8.33
→ 시리즈A를 많이 받을수록 후속 투자도 많지만, 초기 투자 금액만으로는 후속 투자의 약 17%만 설명됩니다.

### 파일
- `ldh_project.ipynb`: 분석 코드 (Google Colab)
- `ldh_project.pptx`: 프로젝트 설명 발표 자료
- `investments_VC.csv`: 원본 데이터
