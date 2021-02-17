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
> year: 2020
>
> volume: 2007.12223v2
>
> url: https://arxiv.org/pdf/2007.12223.pdf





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

