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
| count 1 |0.16143|0.71429|0.16143|0.22377|
| count 5 | **0.42429** | 0.85382 | **0.42429** | **0.52842** |
| count 1  | 0.38571 | 0.71236 | 0.38571 | 0.47446 |
| count 1  | 0.24286 | 0.707937 | 0.24286 | 0.31500 |
| count 1  | 0.41143 | **1.0** | 0.41143 | 0.51364 |
| count 1 
| count 1 
| count 1 
| count 1 
| count 1 