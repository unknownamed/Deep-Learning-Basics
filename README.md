# 머신러닝 학습 노트와 해충 이미지 분류

머신러닝의 기본 개념(지도·비지도 학습, 군집화, 차원 축소)을 정리한 학습 노트와, 해충 이미지 5종 분류를 주제로 모델을 개선해 가는 과정(기초 CNN → MobileNetV2 특징 추출 → 미세 조정)을 담은 노트북·포스터 저장소입니다.

<img src="docs/demo/walkthrough.gif" width="700" alt="해충별 이미지 수, 학습 단계별 정확도, 해충별 분류 비율을 차례로 보여 주는 노트북 그래프">

[노트북 실행 영상 · MP4](docs/demo/walkthrough.mp4) · [분류 비율 정지 그림](docs/demo/confusion-example.png)

위 그래프는 노트북 코드에 입력한 예시 값으로 그렸습니다. 노트북의 모델 함수는 신경망을 학습하지 않고 설명 문구만 출력하므로, 정확도와 분류 비율은 이 저장소에서 측정한 결과가 아닙니다.

`Python` · `Jupyter Notebook` · `NumPy` · `pandas` · `Matplotlib` · `Seaborn`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026년 7월 (커밋 기준 7월 1일~3일) |
| 형태 | 2026년 여름방학 PBL 교육 학습 정리, 개인 |

## 주요 내용

| 자료 | 내용 |
| --- | --- |
| [기초 학습 노트](LEARNING-NOTES.md) | 지도 학습(분류·회귀), 비지도 학습(군집화·연관·차원 축소), 실루엣 점수와 Elbow method, K-means, GMM, PCA, t-SNE를 그림과 함께 정리 |
| [해충 분류 노트북](Project/해충_학습모델.ipynb) | 5종 해충 소개, 모델 3단계 설명, 단계별 비교표·그래프, 혼동 행렬, 스마트팜 감지 리포트 예시 |
| [포스터 PDF](Project/해충_학습모델_포스터.pdf) | 연구 배경과 모델 개선 과정을 한 장으로 정리 |

분류 대상은 갈색날개매미충, 미국선녀벌레, 썩덩나무노린재, 작은뿌리파리, 담배거세미나방입니다.

## 노트북이 보여 주는 단계

| 단계 | 모델 | 노트북의 예시 정확도 |
| --- | --- | ---: |
| 1 | 사전학습 없는 3층 CNN | 68.4% |
| 2 | MobileNetV2 백본을 고정한 특징 추출 | 88.5% |
| 3 | 백본 상층부를 풀고 학습률 1e-5로 미세 조정 | 96.4% |

혼동 행렬은 행 하나를 기준으로 읽습니다. 작은뿌리파리 행은 예측 열 순서대로 0%, 2%, 1%, 96%, 1%이고, 각 행의 합은 100%입니다. 단계별 정확도 96.4%와 이 행의 96%는 서로 다른 값입니다.

## 실행 방법

저장소의 노트북 코드 셀을 `numpy`, `pandas`, `matplotlib`, `seaborn`이 설치된 Python에서 처음부터 끝까지 실행해 오류 없이 끝나는 것을 확인했습니다. Jupyter 화면에서 여는 방법은 직접 확인하지 않았습니다.

```bash
git clone https://github.com/unknownamed/Deep-Learning-Basics.git
cd Deep-Learning-Basics
python -m venv .venv
# Windows: .\.venv\Scripts\Activate.ps1 / macOS·Linux: source .venv/bin/activate
python -m pip install jupyter numpy pandas matplotlib seaborn
jupyter notebook Project/해충_학습모델.ipynb
```

그래프의 한글 글꼴은 Windows는 맑은 고딕, macOS는 AppleGothic, 그 밖의 환경은 NanumGothic으로 설정되어 있습니다.

## 구조

```text
.
├── LEARNING-NOTES.md         # 기초 학습 노트
├── images/                   # 학습 노트에 쓴 그림
├── Project/
│   ├── 해충_학습모델.ipynb    # 해충 분류 노트북
│   └── 해충_학습모델_포스터.pdf
└── docs/
    ├── demo/                 # 노트북 그래프 영상과 정지 그림
    └── learning-notes.md     # 학습 노트 사본
```

## 참고

- 원본 README는 [학습 노트](LEARNING-NOTES.md)에 그대로 남아 있습니다.
