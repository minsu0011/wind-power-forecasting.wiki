# 설치와 실행

```bash
pip install -r requirements.txt
python -m pytest tests/test_metric.py -q
```

대회 원본은 info.xlsx와 train/test의 LDAPS·GFS, 발전량 label 등 요구 구조를 맞춰 준비합니다. 특징 생성에는 원본 경로와 새 출력 캐시 경로를 지정합니다.

```bash
python scripts/build_features.py --raw-dir data/local/open --cache-dir artifacts/cache
```

캐시 생성 후 [train_dev.py](https://github.com/minsu0011/wind-power-forecasting/blob/main/scripts/train_dev.py)의 인자로 개발 실험을 실행할 수 있습니다. 원본 입력이 없는 상태에서 모델 결과를 자동 생성하지 않습니다.

평가 기간별 결과와 사용 이력은 [평가 문서](https://github.com/minsu0011/wind-power-forecasting/wiki/Validation-and-Results)에 있습니다.

[특징 생성 코드](https://github.com/minsu0011/wind-power-forecasting/blob/main/scripts/build_features.py) · [평가 코드](https://github.com/minsu0011/wind-power-forecasting/blob/main/src/metric.py) · [기존 모델 계보](https://github.com/minsu0011/wind-power-forecasting/blob/main/docs/model-evolution.md)
