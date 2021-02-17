# 1. Dataset

## 1-1. ATIS(Airline Travel Information Systems)
- 링크
    - [https://github.com/microsoft/CNTK/tree/master/Examples/LanguageUnderstanding/ATIS](https://github.com/microsoft/CNTK/tree/master/Examples/LanguageUnderstanding/ATIS)
    - [https://www.kaggle.com/siddhadev/ms-cntk-atis?select=atis.train.slots.csv](https://www.kaggle.com/siddhadev/ms-cntk-atis?select=atis.train.slots.csv)
- 요약 : Official Airline Guide (OAG, 1990)로 부터 얻어진 데이터셋
- Train / Dev / Test set 개수:  4478, 500, 893 utterance
- Intent Category 개수:  17
- 예제

    ![atis](https://user-images.githubusercontent.com/47970983/108066421-a9c1df00-70a2-11eb-99f2-62dcd519032c.png)

## 1-2. SNIPS 
- 링크
    - [https://paperswithcode.com/dataset/snips](https://paperswithcode.com/dataset/snips)
    - [https://github.com/sonos/nlu-benchmark/tree/master/2017-06-custom-intent-engines](https://github.com/sonos/nlu-benchmark/tree/master/2017-06-custom-intent-engines)
    - [https://snips-nlu.readthedocs.io/en/latest/installation.html](https://snips-nlu.readthedocs.io/en/latest/installation.html)
- 요약 : SearchCreativeWork, GetWeather,  Book Restaurant, PlayMusic, AddToPlaylist, RateBook, SearchScreeningEvent 총 7가지의 category를 가진 dataset

## 1-3. The Facebook’s multilingual dataset 
- 링크
    - [https://github.com/sz128/slot_filling_and_intent_detection_of_SLU](https://github.com/sz128/slot_filling_and_intent_detection_of_SLU)
    - 논문 : [https://www.aclweb.org/anthology/N19-1380.pdf](https://www.aclweb.org/anthology/N19-1380.pdf)
- 요약: 페이스북에서 제공한  3가지 언어로 각각 English(43k), Spinish(8.6k), Thai(5k)를 포함한 weather, alarm, reminder를 도메인을 가진 데이터
![facebook](https://user-images.githubusercontent.com/47970983/108066413-a7f81b80-70a2-11eb-854b-47e62d4bfb7b.png)

## 1-4. AIHUb 한국어 대화 데이터셋
- 링크
    - [https://aihub.or.kr/aidata/85](https://aihub.or.kr/aidata/85)
- 요약 - 소상공인 및 공공민원 10개 분야에 대한 1만건 이상의 대화 데이터, Main과 Sub Intent가 명시되어 있으며, 지식베이스를 slot으로 활용가능함
![aihub](https://user-images.githubusercontent.com/47970983/108066419-a9294880-70a2-11eb-8002-689a6bace43a.png)

## 1-5. 기타
- intent는 없고, slot만 있는 데이터셋 (https://github.com/sz128/slot_filling_and_intent_detection_of_SLU)
    - MIT_Restaurant_Movie_corpus 
    - E-commerce Shopping Assistant (ECSA) from Alibaba (in chinese)
    - CoNLL-2003 NER

# 2. 논문

# 2-1. Background

- Intent classification(의도 분류) : 특정 문장과 그 문장의 의미하는 의도 라벨링을 셋으로 하여, 어떤 문장에 대한 의도파악을 그 목적으로 한다.
    - 안녕하세요 → Intent : 인사
- Slot filling : 몇 개의 정보(Slot)을 알아내야 답을 줄 수 있을 때 그 몇개의 정보를 다 채워넣는(Filling) 것으로, 모든 슬롯이 다 채워질 떄까지 질문한다.
    - 유저가 '날씨 알려줘'라고 했을 때 필요한 Slot이 위치와 시간이라면, 위치와 시간을 알아낼 수 있는 질문을 하여 slot을 채워야 한다.

## 2-2. 논문리뷰 : BERT for joint Intent Classification and Slot Filling 
- 논문 : https://arxiv.org/pdf/1902.10909.pdf
### 1) Abstract

- Intent Classification과 Slot filling Task는 NLU에 필수 Task이다.
- 이 논문에서는 BERT를 베이스로 의도분석과 Slot filling Task를 결합하는 모델에 제안한다.
- 이 모델은 attention기반의 RNN모델과 Slot-gated Model보다 여러 데이터셋에서 Classification accuracy, slot filling F1, sentence-level의 semantic frame accuracy가 크게 향상되었음을 보여줌
    - Classification accuracy : 전체 label 중 정답을 맞춘 label의 비율
    - slot filling F1 Score : $2 * (Precision * Recall)/(Precision + Recall)$
    - sentence-level semantic frame accuracy : 각 sentence의 intent정확도 * slot정확도의 평균
        - [https://github.com/monologg/JointBERT/blob/7497631c2065f3f7be853b893e0730676745e0fe/utils.py#L87](https://github.com/monologg/JointBERT/blob/7497631c2065f3f7be853b893e0730676745e0fe/utils.py#L87)
    ![code](https://user-images.githubusercontent.com/47970983/107218787-743e4580-6a53-11eb-8f3a-70cfbce8b284.png)

### 2) Introduction

- Intent Classification은 쿼리의 의도를 예측하고, Slot filling은 semantic concepts을 추출한다.

    ![table_1](https://user-images.githubusercontent.com/47970983/107218789-74d6dc00-6a53-11eb-851b-4d4fab4f1956.png)  
    Table 1: An example from user query to semantic frame.

- data sparsity를 해결하기 위해 pretrained Model들이 제안되었다.
- 이 모델을 통해 2가지 기술적 기여를 하고자 한다.
    1. NLU의 일반화를 위해 pre trained model인 BERT를 활용한다.
    2. BERT기반의 joint Model을 제안하여 기존의 모델들의 비해 여러 지표에서 크게 성능이 향상됨을 입증한다.

### 3) Proposed Approach

![figure_1](https://user-images.githubusercontent.com/47970983/107218796-76080900-6a53-11eb-87c7-eaf89b4ef7a0.png)

- 입력 문장은 WordPiece Embedding을 사용하여 토큰화 시킴
- BERT의 input은 x = (x1, ...., xt)로 정의
- BERT의 output은 H = (h1, ... , hT)로 정의
- CLS Token hidden state를 h1이라고 할 때, Intent는 다음의 식으로 예측한다.

    ![function_1](https://user-images.githubusercontent.com/47970983/107218793-76080900-6a53-11eb-82fe-da40351e5cbf.png)

- CLS 이후 Token들의 output을 가지고 slot filling label들을 분류한다. 각 input token들의 filling label의 여부를 예측한다.

    ![function_2](https://user-images.githubusercontent.com/47970983/107218792-756f7280-6a53-11eb-91cc-85d1679d0fce.png)

- sentencepiece로 쪼개진 Token단위가 filiing label의 단위와 다르다면 어떻게 될까?
    - ex) '서울특별시 금천구' 가 [서울, 특별시, 금천구] 로 쪼개진 상태에서 위치 slot을 채울려면 서울, 특별시, 금천구 3가지 token의 label을 모두 위치로 맵핑시켜야 한다.
- Objective
    
    ![function_3](https://user-images.githubusercontent.com/47970983/107219125-fa5a8c00-6a53-11eb-904e-fe784882aefe.png)

- $p(y^i, y^S|x)$의 최대화를 목적으로 한다.
- fintuning 시 cross entropy loss의 minimizing을 한다.

- Conditional Random Field(CRF)
    - slot label 예측은 주변 단어의 예측에 따라 결과가 달라지며, CRF로 성능을 개선시킬 수 있다.

### 4) Experiments and Analysis

- Dataset : ATIS and Snips
    - ATIS :
        - Training, development, test set : 4478, 500, 893 utterances
        - 120개 slot label, 21개 intent types
    - Snips :
        - Training, development, test set : 13084. 700. 700 utterances
        - 72개 slot label, 7개 intent types
    - Snips 이 ATIS 보다 더 많은 도메인과 Vocabulary를 가짐
- 실험 환경 및 hyperparameter
    - BERT_base : 12 layers, 768 hidden states, 12 heads
    - pretrained Dataset : BooksCorpus(800M words), English Wikipedia(2500M words)
    - maximum length : 50, batch size 128, optimization : Adam, learning rate : 5e-5, dropout 0.1
- result
    - 모델별 비교
    - intent classification accuracy, slot filling F1, and sentence-level semantic frame accuracy (%)
    - 기존의 sota인 Slot-Gated 모델보다 모든 측면에서 훨씬 개선됨

        ![result_1](https://user-images.githubusercontent.com/47970983/107218791-756f7280-6a53-11eb-83d8-5781b318110f.png)

    - Snips - epochs별 비교결과

    ![result_2](https://user-images.githubusercontent.com/47970983/107218799-76a09f80-6a53-11eb-9b77-f1a280e387d7.png)

    - Intent 정확도는 20 epoch 까지는 증가하고 20 epoch 이후 감소
    - slot 정확도는 30 epoch 까지는 증가하고 40 epoch 이후 감소

### 5) 결론

- 요약 : input으로 query문장을 넣으면 CLS토큰의 output으로 Intent label이 나오며, 문장 토큰들이 output으로 slot label이 나오는 모델

## 2-3. 논문리뷰 : A Novel Bi-directional Interrelated Model for Joint Intent Detection and Slot Filling
- 논문링크 : https://arxiv.org/pdf/1907.00390v1.pdf
- 결과
    ![image](https://user-images.githubusercontent.com/47970983/108200922-78a8e380-7162-11eb-986c-a11c02be4f9d.png)
## 2-4. 논문리뷰 : Joint Slot Filling and Intent Detection via Capsule Neural Networks
- 논문링크 : https://arxiv.org/pdf/1812.09471v2.pdf
- 결과
    ![image](https://user-images.githubusercontent.com/47970983/108200960-88282c80-7162-11eb-8d87-93d697bfa2bf.png)