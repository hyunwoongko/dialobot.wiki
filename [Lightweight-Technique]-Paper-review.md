# Lightweight Technique

살펴볼 경량화 기법

- Distillation
- Pruning
- Quantization



## Distillation

### Paper

1. DistilBERT, a distilled version of BERT: smaller, faster, cheaper and lighter

> author: Victor SANH, Lysandre DEBUT, ulien CHAUMOND, Thomas WOLF
>
> year: 2020
>
> volume: 1910.01108v4
>
> url: https://arxiv.org/pdf/1910.01108.pdf

- Abstract

  - pre-train에서 fine-tuning으로 추세가 바뀌고 있지만 기본 모델이 너무 커서 활용이 어려움
  - smaller general purpose language representation model을 제안
  - BERT보다 모델사이즈가 40%작고 속도는 60%빠르며 성능은 97%를 유지

- Knowledge Distillation

  - 큰 teacher model을 따라하는 작은 student model을 만들어내는 것
  - teacher model의 near-zero 확률도 그대로 학습
  - training loss은 distillation loss와 supervised training loss(MLM)의 linear combination임
  - distillation loss는 teacher model의 output 활용
  - training 간에는 softmax에 temperature 적용, inference간에는 temperature=1 적용(1일때 일반 softmax와 같음)

- DistillBERT

  - structure : 기본적으로 BERT와 구조가 같으나 token type embedding과 pooler layer는 제거
  - initialization : teacher model의 layer 2개 당 1개만 가져와 student model 초기화
  - distillation : gradient accumulation을 활용해 매우 큰 batch(batch당 4K example)로 distil
  - data : BERT와 같은 corpus
  - computer power : 8 16GB V100GPU에서 90시간

  <img width="733" alt="DistilBERT_fig2" src="https://user-images.githubusercontent.com/55227276/108185217-67a2a700-714f-11eb-96b3-153654cf85c0.png">

  

2. TinyBERT: Distilling BERT for Natural Language Understanding

> author: Xiaoqi Jiao, Yichun Yin, Lifeng Shang, Xin Jiang, Xiao Chen, Linlin Li, Fang Wang, Qun Liu
>
> year: 2020
>
> volume: 1909.10351v5
>
> url: https://arxiv.org/pdf/1909.10351.pdf

- Abstract

  - pre-train 모델은 성능향상을 많이 시켰지만 좋은 컴퓨터 소스가 필요
  - 속도 빠르고 모델크기 줄이면서 성능은 보존하는 방법으로 transformer distillation method 디자인
  - teacher model인 BERT보다 모델 사이즈가 7.5배 작고 속도는 9.4배 빠르며 성능은 96.8%

- Introduction

  - 3가지 타입의 loss function 디자인 : output of the embedding layer, hidden states and attention matrices, logit output of prediction layer

  - two-stage distillation 사용 : general domain에서 distillation, task specific한 distillation(이미지 참고)

    <img width="703" alt="TinyBERT_fig1" src="https://user-images.githubusercontent.com/55227276/108186806-2ad7af80-7151-11eb-9d89-69a887996fe1.png">

- Method

  - 



3. Patient Knowledge Distillation for BERT Model Compression

> author: Siqi Sun, Yu Cheng, Zhe Gan, Jingjing Liu
>
> year: 2019
>
> volume: 1908.09355v1
>
> url: https://arxiv.org/pdf/1908.09355.pdf



4. Pre-trained Summarization Distillation

> author: Sam Shleifer, Alexander M. Rush
>
> year: 2020
>
> volume: 2010.13002v2
>
> url: https://arxiv.org/pdf/2010.13002.pdf

- Abstract

  - summarization model을 distill하는 세 가지 방법이 있음
    - BERT를 direct distill함
    - pseudo-labeling 통해 distill함
    - shrink and fine-tune(SFT): distill하기보다 parameter를 copy하고 fine-tuning함

  - 이 세 가지 방법을 distillation of Pegasus와 BART에 대해서 비교함
  - SFT가 CNN/Daily Mail dataset에서 knowledge distillation과 pseudo-labeling보다 더 좋은 성능을 보였음
  - 그러나 더 추상적인 XSUM dataset에서는 pseudo-labeling보다 낮은 성능을 보였음

- Experimental Setup

  - CNN, XSUM에 대해 실험
  - CNN 요약은 3개의 긴 문장으로 돼있고 문서의 첫부분 텍스트와 비슷한 경향이 있음
  - XSUM 요약은 BBC 뉴스기사에서 제거된 첫 번째 문장임
  - 둘 다 요약의 길이가 짧고 XSUM이 CNN보다 더 abstractive한 요약임
  - Generation and Evalutaion
    - distilled models에 beam search를 사용
    - summary quality를 평가하기 위해 rouge_scorer 패키지 사용
    - BART paper와 다르게 tokenize나 scoring전에 summary를 preprocessing하지 않음(약간 점수가 더 낮아짐)
    - 속도 비교를 위해 summaries per second를 측정함(batch 32, mixed precision for BART on 1 GPU, full precision for Pegasus)
  - Translation Experimetns
    - WMT 2016 English-Romanian Dataset 사용
    - mBART(많은 언어에 대해 pre-trained, 두 언어에 대해 fine-tuned), Marian(처음부터 두 언어에 대해 trained) 두 개를 teacher로 함
    - post-processing이 되지 않은 BLEU로 평가함
  - Training
    - 5 epoch가 끝나거나 4번의 연속적인 평가에서 validation score가 더 증가하지 않으면 학습을 멈춤
    - full sized encoder를 사용할때는 parameters를 training하는 동안 freeze함
    - initial experiments에는 큰 효과가 없지만 fine-tuning은 5배 빠르게 만듦
    - positional and token embeddings도 freeze함
  - Effort
    - 다 똑같은 공수를 들이지는 않았고 잘되는게 있으면 그걸 많이 함
  - Model Notation
    - dBART-12-3 : teacher가 BART이고, 12 encoder layers와 3 decoder layers라는 뜻

- Results

  ![distillbart_tb5](https://user-images.githubusercontent.com/55227276/109809409-9babbb00-7c6b-11eb-8220-4ae3e658941b.PNG)

  - 다른 task들에 대한 3개 approach 성능임

  - CNN에 SFT가 둘 다 좋았고

  - XSUM에서는 BART, KD가 좋았고, Pegasus, PL이 좋았음

  - EN-RO translation dataset에서는 PL이 teacher model로 가장 좋았음

    ![distillbart_tb6_tb7](https://user-images.githubusercontent.com/55227276/109809491-b0884e80-7c6b-11eb-87c9-b209e36bd668.PNG)

  - XSUM과 CNN에서의 다른 많은 student model에 대한 score와 inference time임

  - distillation method와 관계없이 주어진 size에서 best student를 나타내는 표임

  - context의 3/4는 performance losses와 significant speedup에서 minor한 성능을 보임

  - XSUM에서 12-3과 12-6 BART student가 teacher보다 93% 성능이 좋았고 43% 빨랐음, 반면 Pegasus student는 teahcer의 ROOUGE-2 point보다 더 떨어졌음

  - CNN에서 12-6 BART student는 teacher보다 좋았으며 Pegasus는 teacher과 비슷했음

  - tb5보다 tb6에서 BART/XSUM 12-3 student가 더 좋은 점수를 보임

- Analysis

  - how does initialization impact distillation?

    ![distillbart_tb8](https://user-images.githubusercontent.com/55227276/109809786-0f4dc800-7c6c-11eb-91f5-a3c7cc3a3f14.PNG)

  - when does Pseudo-Labeling help performance?

    ![distillbart_tb10](https://user-images.githubusercontent.com/55227276/109810113-766b7c80-7c6c-11eb-9f4c-f6aede847a82.PNG)

  - do changes to kd-loss improve preformance?

  - inference time analysis

- Conclusion



## Pruning

### Paper

1. When BERT Plays the Lottery, All Tickets Are Winning

> author: Sai Prasanna, Anna Rogers, Anna Rumshisky
>
> year: 2020
>
> volume: 2005.00561v2
>
> url: https://arxiv.org/pdf/2005.00561.pdf



2. The Lottery Ticket Hypothesis for Pre-trained BERT Networks

> author: Tianlong Chen, Jonathan Frankle, Shiyu Chang, Sijia Liu, Yang Zhang, Zhangyang Wang, Michael Carbin
>
> year: 2019
>
> volume: 2007.12223v2
>
> url: https://arxiv.org/pdf/2007.12223.pdf

- Abstract
  - 



## Quantization

### Paper

1. TernaryBERT: Distillation-aware Ultra-low Bit BERT

> author: Wei Zhang, Lu Hou, Yichun Yin, Lifeng Shang, Xiao Chen, Xin Jiang, Qun Liu
>
> year: 2020
>
> volume: 2009.12812v3
>
> url: https://arxiv.org/pdf/2009.12812.pdf



2. Q-BERT: Hessian Based Ultra Low Precision Quantization of BERT

> author: Sheng Shen, Zhen Dong, Jiayu Ye, Linjian Ma†, Zhewei Yao, Amir Gholami, Michael W. Mahoney, Kurt Keutzer
>
> year: 2019
>
> volume:1909.058402v2
>
> url: https://arxiv.org/pdf/1909.05840.pdf



3. Q8BERT: Quantized 8Bit BERT

> author: Ofir Zafrir, Guy Boudoukh, Peter Izsak, Moshe Wasserblat
>
> year: 2019
>
> volume: 1910.06188v2
>
> url: https://arxiv.org/pdf/1910.06188.pdf





---

BERT-of-Theseus: Compressing BERT by Progressive Module Replacing

> author: Canwen Xu, Wangchunshu Zhou, Tao Ge, Furu Wei, Ming Zhou
>
> year: 2020
>
> volume: 2002.02925v4
>
> url: https://arxiv.org/pdf/2002.02925.pdf