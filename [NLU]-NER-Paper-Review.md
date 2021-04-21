# Named Entity Recognition



## 1. Recent Trends in Named Entity Recognition(NER)

> author: Arya Roy
>
> year: 2021
>
> volume: 2101.11420v1
>
> url: https://arxiv.org/pdf/2101.11420.pdf

---

### A Brief History

#### Supervised learning

- Hidden Markov Models (HMM)
- Decision Trees
- Maximum Entropy Models (ME)
- Support Vector Machines(SVM) 
- Conditional Random Fields (CRF)

-> CRF는 차별적 특징을 학습하는 것인데, 지도학습은 사용할 수 있는 구조화 된 텍스트에 제한이 있음

![1-1](https://user-images.githubusercontent.com/55227276/114699816-bc335e80-9d5b-11eb-8b26-f2078980606a.png)



#### Semi-supervised learning

- Joint Entity Recognition and Linking(semi-CRF)

-> NER과 entity link간의 종속성까지 학습



#### Unsupervised learning

-> 입력단어의 context에서 feature를 생성하기 위해 등장



최근에는 단방향 LSTM, BiLSTM, LSTM-CNN, BiLSTM-CRF, s-LSTM 등 딥러닝 방법들이 사용되고 있음

---

### Features and Data

#### Unlabelled Text

unlabel text가 NER 성능을 향상시킬 수 있음

#### Gazeteers

domain specific한 사전을 뜻하는 것으로 이를 잘 구축해야 성능이 향상됨

#### Word Embeddings

pre-trained word embedding 사용

#### Character Embeddings

언어의 형태학적 특징 고려, 형태학적으로 풍부한 언어에 대한 성능이 더 좋음

#### Model Specification

- CNN, RNN, LSTM, GRU



## 2. A Survey on Deep Learning for Named Entity Recognition

> author: Jing Li, Aixin Sun, Jianglei Han, Chenliang Li
>
> year: 2020
>
> volume: 1812.09449v3
>
> url: https://arxiv.org/pdf/1812.09449.pdf



### Model Summary

![스크린샷, 2021-04-14 20-47-43](https://user-images.githubusercontent.com/55227276/114705436-b42aed00-9d62-11eb-92a2-c04bb54c8f1b.png)



## 3. Toward zero-shot Entity Recognition in Task-oriented Conversational Agents

> author: Marco Guerini, Simone Magnolini, Vevake Balaraman, Bernardo Magnini
>
> year: 2018
>
> url: https://www.aclweb.org/anthology/W18-5036.pdf



### Intoduction

현재의 supervision기반의 entity recognition approaches(=pattern-based approach)는 다양한 entity name을 관리하기 위해 대량의 supervision이 필요함

따라서 특정 category에서의 entity name을 활용하여 neural model을 학습시키고 user utterance에서 본 적 없는 새로운 entity에 대해 label을 붙이는 gazetteer-based approach를 제안

domain : e-commerce(furniture, food, clothing)

language : english, italian



### Background and Related Work

#### Entity Recognition

Entity Recognition은 sequence labeling task로 주어진 utterance의 token에 entity category label을 붙이는 것

![category label](https://user-images.githubusercontent.com/55227276/115542322-222f6100-a2db-11eb-8447-68252b2c53d8.png)

entity classes 종류

- named entity
- nominal entity: entity를 묘사하기 위한 명사구 표현으로 하나 혹은 그 이상의 토큰으로 구성

nominal entity는 새로운 entity name을 생성하기 위해 entity name들을 조합하는 것이 가능하며 접속사도 빈번히 등장

negative training samples만들 때 이런  nominal entity의 장점 활용함



#### Zero-shot Learning

conversational agents에서 annotated data와 unannotated data가 모두 부족함

따라서 실제 대화도 여전히 다른 domain과 언어에서 폭넓게 사용되지 못함

일부  category에서 entity name의 repository를 얻기 쉬움(side information)

이 side information repository을 zero-shot learning에 활용했음



#### Synthetic Data Generation

negative training examples을 만드는 것과 

성능 측정을 하기 위해 utterance의 lexicalization을 만드는데 synthetic data generation을 활용함



### NN_g Entity Recognition

gazetteer-based approach에는 neural classifier와 entity tagger 두 가지가 필요

#### NN_g Classifier

gazetteer-based approach의 핵심

token의 input sequence를 entity 혹은 non-entity로 분류하는 분류기

구조

- 3-layer biLSTM(layer당 120 unit)와 dropout layer(0.5)

  (multilayer biLSTM 선택 이유는 entity name의 compositional structure의 내부 표현을 구축하기 위함과 이런 structure로 같은 category내 새로운 entity name을 생성하기 위함)

- output layer를 CRF대신 softmax로 함

  (softmax 선택 이유는 softmax layer는 어떤 카테고리에 대해 이전 layer에 기반하여 positive 혹은 negative에 대한 확률을 주기 때문)

  

![model_structure](https://user-images.githubusercontent.com/55227276/115542221-062bbf80-a2db-11eb-8751-96674dcf6dbb.png)

##### Synthetic Training Data

학습을 위해 positive example과 negative example이 필요

negative example을 얻기 위해 gazetteer G의 entity name i에 대해 아래의 것들을 사용

- i의 sub-sequence 
- i의 시작 혹은 끝에 token을 추가

positive하나 당 negative 2개를 선택하였고, negative에서 sub-sequence와 token 추가한 것의 비율은 1:2로 함

##### Classifier Features

2개의 word embeddings(generic, specific)와 char-based embedding, 수작업으로 만들어진 7개 feature를 결합함

___generic embedding___

- 영어는 English Gigaword version5로, 이탈리아어는 이탈리아 Wikipidia dump를 이용

- embedding dimension: 64

- minimum word frequency cutoff: 4

- window size: 8

___specific embedding___

- 각 domain에 특정한 언어 사용을 파악하는데 사용
- training gazetteer의 corpus를 사용해 추출함
- dimension: 30
- minimum word frequency cutoff: 1
- window size: 2

___char-based embedding___

- domain gazetteers의 학습에 사용
- oov나 misspellings을 위해 사용

- dimension: 50

___handcrafted features___

- entity name 내 실제 token의 위치
- entity name의 길이
- gazetteer에 있는 token의 빈도
- 특정 token을 포함하는 entity name의 평균 길이
- entity name에서 token의 평균적인 위치
- entity name에서 이전 token을 참조할 bigram 확률
- token과 관련된 모든 가능한 PoS 목록



#### NN_g Tagger

 nueral classifier가 적용된 후에 classifier에서 산출된 confidence score에 따라 후보들을 ranking하고

이전과 overlapping되지 않는 후보들을 선택하여 entity를 결정함

![tagger](https://user-images.githubusercontent.com/55227276/115548575-96213780-a2e2-11eb-9b61-31d9773e31d5.png)



### Experimental Setting

#### Entity Recognition Algorithm

##### Rule-based entity recognition

terminological-driven, rule-based named entity recognizer 모두 사용

(entity 사전과 chunk에 따른 규칙의 이점 모두 활용하기 위해서)

compositional entity에 적합할 것이라고 생각

##### Neural pattern-based entity recognition

(Lample et al., 2016) 에 소개된 biLSTM사용

utterance의 token에 대한 input embedding이 주어지면  context vector를 생성하여 CRF layer에서 이를 사용해 출력 유형에 맞게 분류

NN_p model을 훈련하기 위해 pre-trained embeddings을 사용

context를 인식하는데 효과적일 것이라고 생각 

하지만 제한된 데이터로 훈련하기 때문에 tag 순서에 오류 발생하기 쉽다고 생각



#### Datasets

##### Entity Gazetteers (positive samples for NN_g)

##### Synthetic Gazetteers(positive + negative examples for NN_g)

##### Synthetic Utterances(training for NN_p, test data for all approaches)



### Experiments and Results

#### Experiments with NN_g on SG

모든 feature를 다 조합했을 때 F1, SDV 둘 다 가장 좋은 결과를 냄

이렇게 다 조합한 것이 평균적으로 가장 좋은 성능을 보여준다는 의미

![table4](https://user-images.githubusercontent.com/55227276/115549439-9e2da700-a2e3-11eb-8914-a14c00a3b2ec.png)

#### Experiments and Comparison on SU

rule-based나 NN_p보다 NN_g가 모든 언어 및 도메인에서 좋은 결과를 냄

entity name의 복잡도가 큰 영향을 미침

![table5](https://user-images.githubusercontent.com/55227276/115549447-a1289780-a2e3-11eb-9ca4-5c798482498b.png)



존재하는 entity 수에 따른 F1 값을 보면 NN_g의 변동률이 가장 적음

![table6](https://user-images.githubusercontent.com/55227276/115550837-4728d180-a2e5-11eb-94f5-d4e3a051dc30.png)



## 4. Zero-Resource Cross-Lingual Named Entity Recognition

> author: M Saiful Bari, Shafiq Joty, Prathyusha Jwalapuram
>
> year: 2019
>
> volume: 1911.09812v1
>
> url: https://arxiv.org/pdf/1911.09812v1.pdf
