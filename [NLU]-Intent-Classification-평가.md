# 1. SNIPS Dataset
- Total Label : 7개(AddToPlaylist, BookRestaurant, GetWeather, PlayMusic, RateBook, SearchCreativeWork, SearchScreeningEvent)
- Train utterances / Test utterances : 13784 / 700
  - Train utterance
    - AddToPlaylist : 1942
    - BookRestaurant : 1973
    - GetWeather : 2000
    - PlayMusic : 2000
    - RateBook : 1956
    - SearchCreativeWork : 1954
    - SearchScreeningEvent : 1959
  - Test utterance
    - 각 100 utterance

## 1-1. Modify Label
- modify 1 : 첫문자만 대문자, 띄어쓰기 ex) AddToPlaylist -> Add to playlist
- modify 2 : 전체 소문자, 띄어쓰기 ex) AddToPlaylist -> add to playlist
- modify 3 : 첫문자만 대문자, 띄어쓰기, 소괄호 ex) AddToPlaylist -> 'Add to playlist'
- modify 4 : 전체 소문자, 띄어쓰기, 소괄호 ex) AddToPlaylist -> 'add to playlist'

- classifier result

| model \ metrics | accuracy | precision | recall | f1 score |
|---|:---:|---:|---:|---:|
|basic|0.22857|0.27525|0.22857|0.17759|
|modify 1|**0.55143**|0.48788|**0.55143**|**0.48975**|
|modify 2|0.45857|0.52277|0.45857|0.41709|
|modify 3|0.33429|0.50104|0.33429|0.23940|
|modify 4|0.46429|**0.63163**|0.46429|0.430818|

- both result

| model \ metrics | accuracy | precision | recall | f1 score |
|---|:---:|---:|---:|---:|
| basic|0.16143|0.71429|0.16143|0.22377|
| modify 1 | **0.42429** | 0.85382 | **0.42429** | **0.52842** |
| modify 2 | 0.38571 | 0.71236 | 0.38571 | 0.47446 |
| modify 3 | 0.24286 | 0.707937 | 0.24286 | 0.31500 |
| modify 4 | 0.41143 | **1.0** | 0.41143 | 0.51364 |

- modify 1 이 accuracy가 더 낮아보이지면 실제로는 딱 한 문장 때문에 0.85382의 결과가 나옴
  - modify 1 : fallback이 아닌 문장 299개, 틀린 문장 1문장
    - 661번 문장 : I want to see Shattered Image. / T : Search screening event / P : Search creative work
  - modify 5 : fallback이 아닌 문장 289개, 틀린 문장 0문장

# 1-2. Number of Retriever Training Data
- 각 라벨별로 1, 5, 10, 20, 50, 100, 200, 500, 1000, 1500, 2000개씩 샘플링하여 학습 진행 후 test set으로 평가

| model \ metrics | accuracy | precision | recall | f1 score |
|---|:---:|---:|---:|---:|
| count 1 | 0.04571 |0.85714 | 0.04571 | 0.08400 |
| count 5 | 0.11 |0.88095 | 0.11 | 0.18623 |
| count 10 | 0.19 |0.95238 | 0.19 | 0.29542 |
| count 20 | 0.24429 |0.95330 | 0.24429 | 0.36679 |
| count 50 | 0.35 |0.99730 | 0.35 | **0.48341** |
| count 100 | 0.44286 |0.99762 | 0.44286 | 0.58372 |
| count 200 | 0.49571 |0.99248 | 0.49571 | 0.63778 |
| count 500 | 0.59857 |0.98378 | 0.59857 | 0.73136 |
| count 1000 | 0.67571 |0.98320 | 0.67571 | 0.79303 |
| count 1500 | 0.73714 |0.98719 | 0.73714 | 0.83792 |
| count 2000 | 0.74143 |0.98529 | 0.74143 | 0.83933 |

- **f1 score를 기준으로 Data 100개 이상부터는 Retriver의 성능이 좋음**

# 2. KLUE Dataset

# 2-1. Classifier Result

| model \ metrics | accuracy | precision | recall | f1 score |
|---|:---:|---:|---:|---:|
| classifier | 0.17679 | 0.47005 | 0.17679 | 0.10454 |

# 2-2. Number of Retriever Training Data
- 각 라벨별로 1, 5, 10, 20, 50, 100, 200, 500, 1000, 1500, 2000개씩 샘플링하여 학습 진행 후 test set으로 평가

| model \ metrics | accuracy | precision | recall | f1 score |
|---|:---:|---:|---:|---:|
| count 1 | 0.00121 | 0.21943 | 0.00121 | 0.00240 |
| count 5 | 0.02526 | 0.71324 | 0.02526 | 0.03568 |
| count 10 | 0.03580 | 0.71657 | 0.03580 | 0.05348 |
| count 20 | 0.04535 | 0.57540 | 0.04535 | 0.07096 |
| count 50 | 0.08378 | 0.61427 | 0.08378 | **0.12684** |
| count 100 | 0.13682 | 0.61278 | 0.13682 | 0.20231 |
| count 200 | 0.16998 | 0.59426 | 0.16998 | 0.24300 |
| count 500 | 0.24465 | 0.62758 | 0.24465 | 0.32909 |
| count 1000 | 0.29900 | 0.63976 | 0.29900 | 0.38222 |
| count 1500 | 0.33732 | 0.64509 | 0.33732 | 0.41909 |
| count 2000 | 0.35149 | 0.64760 | 0.35149 | 0.42604 |

- **f1 score를 기준으로 Data 50개 이상부터는 Retriver의 성능이 좋음**

# 3. Retriever classification Model 별 비교
- sentence transformers에서 제공하는 4가지 모델(distiluse-base-multilingual-cased-v1, distiluse-base-multilingual-cased-v2, paraphrase-multilingual-MiniLM-L12-v2, paraphrase-multilingual-mpnet-base-v2) 별 성능 비교
  - https://www.sbert.net/docs/pretrained_models.html
- Dataset : SNIPS(영어), KLUE(한국어)
- fallback threshold : 0.6

- SNIPS Dataset

| model \ metrics | Dimension | Size | accuracy | precision | recall | f1 score |
|---|:---:|---:|---:|---:|---:|---:|
| distiluse-v1 | 512 | 482M | 0.74 | **0.99157** | 0.74 | 0.84187 |
| distiluse-v2 | 512 | 481M | 0.74143 | 0.98529 | 0.74143 | 0.83933 |
| MiniLM-v2 | 384 | 418M | 0.83571 | 0.96972 | 0.83571 | 0.89044 |
| mpnet-v2 | 768 | 969M | **0.87429** | 0.96084 | **0.87429** | **0.91296** |

- KLUE Dataset

| model \ metrics | Dimension | Size | accuracy | precision | recall | f1 score |
|---|:---:|---:|---:|---:|---:|---:|
| distiluse-v1 | 512 | 482M | 0.24487 | **0.72749** | 0.24487 | 0.34646 |
| distiluse-v2 | 512 | 481M | 0.35149 | 0.64760 | 0.35149 | 0.42604 |
| MiniLM-v2 | 384 | 418M | 0.47031 | 0.55158 | 0.47031 | 0.48690 |
| mpnet-v2 | 768 | 969M | **0.52333** | 0.63587 | **0.52333** | **0.55492** |


# 4. Retriever classification fallback score 별 비교

## SNIPS

- distiluse-v1 Model

| fallback \ metrics | accuracy | precision | recall | f1 score |
|---|---:|---:|---:|---:|
| 0 ~ 0.3 | 0.97571 | 0.97600 | 0.97571 | **0.97574** |
| 0.4 | 0.97143 | 0.97989 | 0.97143 | 0.97558 |
| 0.5 | 0.92286 | 0.98783 | 0.92286 | 0.95382 |
| 0.6 | 0.74 | 0.99157 | 0.74 | 0.84187 |

- distiluse-v2 Model

| fallback \ metrics | accuracy | precision | recall | f1 score |
|---|---:|---:|---:|---:|
| 0 ~ 0.3 | 0.97286 | 0.97332 | 0.97286 | **0.97284** |
| 0.4 | 0.96286 | 0.96865 | 0.96286 | 0.96558 |
| 0.5 | 0.91571 | 0.98150 | 0.91571 | 0.94720 |
| 0.6 | 0.74143 | 0.98529 | 0.74143 | 0.83933 |

- MiniLM-v2

| fallback \ metrics | accuracy | precision | recall | f1 score |
|---|---:|---:|---:|---:|
| 0.3 | 0.94143 | 0.94219 | 0.94143 | **0.94100** |
| 0.4 | 0.94000 | 0.94198 | 0.94000 | 0.94016 |
| 0.5 | 0.92429 | 0.94724 | 0.92429 | 0.93431 |
| 0.6 | 0.83571 | 0.96972 | 0.83571 | 0.89044 |

- mpnet-v2

| fallback \ metrics | accuracy | precision | recall | f1 score |
|---|---:|---:|---:|---:|
| 0 ~ 0.4 | 0.94714 | 0.94802 | 0.94714 | **0.94710** |
| 0.5 | 0.93571 | 0.94832 | 0.93571 | 0.94141 |
| 0.6 | 0.87429 | 0.96084 | 0.87429 | 0.91296 |

- Total result

| model \ metrics | fallback | Dimension | Size | accuracy | precision | recall | f1 score |
|---|:---:|---:|---:|---:|---:|---:|---:|
| distiluse-v1 | 0.3 | 512 | 482M | 0.74 | 0.97571 | 0.97600 | 0.97571 | **0.97574** |
| distiluse-v2 | 0.3 | 512 | 481M | 0.97286 | 0.97332 | 0.97286 | 0.97284 |
| MiniLM-v2 | 0.3 | 384 | 418M | 0.94143 | 0.94219 | 0.94143 | 0.94100 |
| mpnet-v2 | 0.4  | 768 | 969M | 0.94714 | 0.94802 | 0.94714 | 0.94710 |

## KLUE

- distiluse-v1 Model

| fallback \ metrics | accuracy | precision | recall | f1 score |
|---|---:|---:|---:|---:|
| 0 ~ 0.3 | 0.57835 | 0.63912 | 0.57835 | **0.57818** |
| 0.4 | 0.57626 | 0.64023 | 0.57626 | 0.57768 |
| 0.5 | 0.53058 | 0.66062 | 0.53058 | 0.55963 |
| 0.6 | 0.24487 | 0.72749 | 0.24487 | 0.34646 |

- distiluse-v2 Model

| fallback \ metrics | accuracy | precision | recall | f1 score |
|---|---:|---:|---:|---:|
| 0 ~ 0.3 | 0.54958| 0.61777 | 0.54958 | **0.55000** |
| 0.4 | 0.54837 | 0.61759 | 0.54837 | 0.54923 |
| 0.5 | 0.53003 | 0.62501 | 0.53003 | 0.54224 |
| 0.6 | 0.35149 | 0.64760 | 0.35149 | 0.42604 |

- MiniLM-v2

| fallback \ metrics | accuracy | precision | recall | f1 score |
|---|---:|---:|---:|---:|
| 0 ~0.4 | 0.50170 | 0.57751 | 0.50170 | 0.50555 |
| 0.5 | 0.50159 | 0.57764 | 0.50159 | **0.50557** |
| 0.6 | 0.47031 | 0.55158 | 0.47031 | 0.48690 |

- mpnet-v2

| fallback \ metrics | accuracy | precision | recall | f1 score |
|---|---:|---:|---:|---:|
| 0 ~ 0.4 | 0.59042 | 0.64183 | 0.59042 | **0.58982** |
| 0.5 | 0.58900 | 0.64257 | 0.58900 | 0.58934 |
| 0.6 | 0.52333 | 0.63587 | 0.52333 | 0.55492 |

- Total result

| model \ metrics | fallback | Dimension | Size | accuracy | precision | recall | f1 score | modify |
|---|:---:|---:|---:|---:|---:|---:|---:|---:|
| distiluse-v1 | 0 ~ 0.3 | 512 | 482M | 0.57835 | 0.63912 | 0.57835 | 0.57818 | 0.53266 |
| distiluse-v2 | 0 ~ 0.3 | 512 | 481M | 0.54958| 0.61777 | 0.54958 | 0.55000 | 0.49967 |
| MiniLM-v2 | 0.5 | 384 | 418M | 0.50159 | 0.57764 | 0.50159 | 0.50557 | 0.44965 | 
| mpnet-v2 | 0 ~ 0.4 | 768 | 969M | 0.59042 | 0.64183 | 0.59042 | **0.58982** | 0.53766 |