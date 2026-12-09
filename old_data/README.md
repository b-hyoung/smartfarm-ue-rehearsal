# 이전 스마트팜 CFD와 예측모델 자료

현재 실험인 20261104 묶음 이전에 만든 데이터와 모델 출력을 모았습니다. Git 작업 사본과 기존 로컬 작업 폴더에서 815개 파일을 복사하고 SHA-256으로 대조했습니다. 같은 상대경로에 내용이 다른 버전은 이전사본별_다른버전에 보관했습니다.

| 자료 | 위치 |
|---|---|
| 9월 CFD 계산 결과와 후처리 | [data/runs](data/runs/) |
| 팬 배치별 CFD 학습 데이터와 점수 | [data/fan-dataset](data/fan-dataset/) |
| 팬 RANS-PINN 가중치와 학습·검증 결과 | [data/fan_pinn](data/fan_pinn/) |
| 이전 시뮬레이션 표본 | [data/archive](data/archive/) |
| 이전 CFD 시각화에서 저장한 VDB 27개 | [VDB_implementation](VDB_implementation/) · [11_S3 450초 풍속](VDB_implementation/case11_speed.vdb) · [출처와 입력 조건](VDB_implementation/data_provenance.json) |
| 모델 결과 보고서 | [PINN 요약](docs/pinn_summary/) |
| 파일별 출처와 SHA-256 | [파일목록.csv](파일목록.csv) |

현재 실험의 PINO 3,427개 후보와 18팬 운전표는 [현재 실험 안내](../현재실험_CFD4_RANS-PINN_PINO/README.md)에서 열 수 있습니다.
