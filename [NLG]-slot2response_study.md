## Slot2Response

```
TOD가 단순 chit-chat보다 어려운 문제일 수 있을 것 같다.   
기존 chit-chat에서 가장 부재되어 있는 존재가 memory라고 생각하는데,
TOD가 가능해지려면 반드시 DB형태의 memory가 필수로 필요하다.   
또한 모든 domain에 대한 slot을 사전에 정의하는 것은 불가능할테고, 양질 + 다수의 데이터셋을 구축하는 것 역시 불가능할 것이다.   
1. dynamic하게 변하는 memory혹은 slot에 따라 문장을 유연하게 생성 <- 생성모델이 필요하고..
2. few-shot learning 혹은 controllable generation이 필요...
```

1. 목적
    - slot 혹은 data를 이용해 text generation을 수행하는 논문 리뷰

2. 검색 키워드
    - slot filling
    - text generation based on slot
    - tod tex generation
    - data to text

3. 논문
    - `KG-to-Text Generation with Slot-Attention and Link-Attention`
        - [논문 링크](http://tcci.ccf.org.cn/conference/2019/papers/356.pdf)
        - 발행일: 2019
        - 목적
        - 데이터셋
        - 모델 설계
        - 학습
        - 결과
        - 결론
    - `Template Guided Text Generation for Task-Oriented Dialogue`
        - [논문 링크](https://arxiv.org/pdf/2004.15006.pdf)
        - [코드 링크](https://github.com/google-research/schema-guided-dialogue)
        - 발행일: 2020
        - 목적
          1. 도메인에 독립적인 **단일 모델** 하나를 활용하여 자연어를 생성
          2. 대화가 입력되면, 입력된 단어에 대한 slot을 생성
          3. Slot에 대한 적은 수의 template를 정의 -> slot을 자연어 서술형태로 변현
          4. 각 slot으로부터 생성된 자연어를 t5 model input으로 넣음
          - template 예시
            action: goodbye, template: have a safe ride!
            action: confirm(dest=$X), template: you are going to $X
        - 데이터셋
          1. Shema-Guided dialogue dataset (SGD dataset, [논문 링크](https://arxiv.org/abs/1909.05855), [데이터 링크](https://github.com/google-research-datasets/dstc8-schema-guided-dialogue))
             - 20k annotated multi-domain, tod conversations (사람과 virtual assistant 간의 대화임)
             - 은행, 약속, 여행, 날씨 등 20개 도메인에 대한 대화 데이터
             - intent, slot filling, dialogue state tracking, policy limitation learning(?이건 뭘까요), 답변 등이 tagging
        - 모델 설계     
           ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS_dZhOvsAmLWOQ_3IvmCnmeqi5VbR7Nfya2w&usqp=CAU)    
   
           (1) Policy module로써, 사용자 발화에 대한 action 응답을 출력  
           (2) 간단한 template기반으로 각 action을 자연어 발화로 변환   
           (3) T-5 모델에서 최종 답변 생성!   
        - 학습
             - 모델로 입력되는 slot을 3가지 방법으로 테스트해서 비교해봄
                 - Naive representation
                 - Schema guided representation
                 - Template guided representation
             - t5-small model (6 encoder - 6 decoder layers, 60M)
             -
        - 결과
             - 정성적 평가: 주어진 action에 대한 정보를 올바르게 표현하는가.. unseen slot에 대해서도 잘 표현할 수 있는가..
             - 사람 평가: 크라우드소싱을 통해 대화를 하며 1-3점으로 informativeness & naturalness를 평가
        - 결론
             - t5기반으로 하여, unseen의 slot에서도 자연스럽게 생성해낼 수 있었음
             - template guided가 성능 제일 좋았음 -> NLG의 source로 완성된 문장 형태가 들어가는 것
    - `A Deep Ensemble Model with Slot Alignment for Sequence-to-Sequence Natural Language Generation`
        - [논문 링크](https://www.aclweb.org/anthology/N18-1014.pdf)
        - 발행일: 2018
        - 목적
        - 데이터셋
        - 모델 설계
        - 학습
        - 결과
        - 결론
    - `Table-to-text Generation by Structure-aware Seq2seq Learning`
        - [논문 링크](https://arxiv.org/pdf/1711.09724.pdf)
        - 발행일: 2017
        - 목적
        - 데이터셋
        - 모델 설계
        - 학습
        - 결과
        - 결론
    - `A Hierarchical Model for Data-to-Text Generation`
        - [논문 링크](https://arxiv.org/pdf/1912.10011.pdf)
        - 발행일: 2018
        - 목적
        - 데이터셋
        - 모델 설계
        - 학습
        - 결과
        - 결론
    - `Investigating Pretrained Language Models for Graph-to-Text Generation`
        - [논문 링크](https://arxiv.org/pdf/2007.08426.pdf)
        - 발행일: 2020
        - 목적
        - 데이터셋
        - 모델 설계
        - 학습
        - 결과
        - 결론
    - `Few-shot Natural Language Generation for Task-Oriented Dialog`
        - [논문 링크](https://www.aclweb.org/anthology/2020.findings-emnlp.17.pdf)
        - [코드 링크](https://github.com/pengbaolin/SC-GPT)
        - 발행일: 2020
        - 목적
             - 목적 지향적 dialog generation
             - 기존 template-based나 단순 확률 모델은 annotated data도 많이 필요하고, new domain에 적용 힘들다는 단점 있었음
             - We present FEWSHOTWOZ, the first NLG benchmark to simulate the few-shot learning setting in task-oriented dialog system
             - 이를 위해 SC-GPT 모델을 개발했고, 이 모델은 controllable text generation이 가능하다고 한다!
             - Few domain-specific label만 가지고 few-shot learning이 가능
        - 데이터셋
             - MultiWOZ (Multi-Domain Wizard-of-Oz, [링크](https://github.com/budzianowski/multiwoz)) 기반으로 새롭게 만든 FEWSHOTWOZ
                 - 음식점, 호텔 등등...
                     - 음식점 이름
                     - 별점
                     - 가격대
                     - 전화번호 등...
                 - 해당 정보가 있고.. 각 정보를 기반으로 multi-turn 대화 with meta information & intent
              - Cambridge NLG dataset ([링크](https://github.com/shawnwun/RNNLG))
                  - restaurant, hotel, laptop, tv 관련 주제의 slot-one sentence paired data
              - FEWSHOTWOZ
                  - 7 domain, 50 labeled utterances                  
        - 모델 설계
            - 그냥 GPT 모델에서 Dialog Act token을 입력해서 답변을 구함..
            - ![](https://images.deepai.org/converted-papers/2002.12328/x3.png)
        - 학습
            - GPT-2-Medium (345M)
            - batch: 8, 8 * v100, 20 epochs
            - controllable ability를 극대화 하기 위해 3단계로 학습
                - Massive plain language pre-training
                    - 백본으로는 GPT-2, Massive text data인 OpenWebText 사용
                    - 진짜처럼 문장 잘 생성하더라~
                - Dialog-act controllable pre-training
                    - Continuously pre-train 사용
                    - Dialog act, response가 annoted된 데이터로 학습
                    - SGD, MultiWOZ, Frame Corpus, Facebook Multilingual Dialog Copus 사용
                    - 이 때, 위 그림과 같이 Dailog Act token + response를 하나의 문장으로 여기고 pre-train
                - Finetuning
                    - new domain을 위해.. domain specific 하게 fine-tuning을 하되, pre-trainng과 같은 방식으로 진행했다.. -> 걍 continuously pre-train을 특정 코퍼스로 했다;;
        - 결과
            - 기존 GPT-2보다 잘 생성한다~
            - Informativeness & Naturalness 평가 결과 human performance
            - unseen domain에서 특히 대화를 잘 하더라..
        - 결론
            - 이 모델은 그냥 dialog act (slot) 이 입력됐을 때 만들어야하는 질문을 생성하는 모델
            - 간단하지만 대충해도 된다?는 느낌?;;..
    - `A Simple Language Model for Task-Oriented Dialogue`
        - [논문 링크](https://arxiv.org/pdf/2005.00796.pdf)
        - 발행일: 2020
        - 목적
            - MultiWOZ dataset에서 매우 간단한 방법으로 dialogue state tracking (DST)
            - 대화에 필요한 DB 결과를 입력으로 받아 dialog action을 생성 -> LM에 입력 -> 답변 출력
            - DST, action decision, response generation이 end-to-end로 가능한 시스템
            - nosiy-labeled annotation에서도 강인했다 (MultiWOZ 2.1)
        - 데이터셋
            - MultiWOZ 사용
        - 모델 설계
            - TOD는 크게 3단계로 구분
                - Dialogue state (belief state) tracking
                - Dialogue management (action/decision prediction)
                - response generation
             - simpleTOD에서는 단일 모델로 end-to-end 구성
             - ![](https://www.programmersought.com/images/171/43883d169371027e137e37c853585c3b.png)
             - ![](https://www.programmersought.com/images/244/1e8d2bafbe0fca275a7fdb1433996404.png)
        - 학습
             - 이 모델도 GPT-2 기반인데, TOD를 위한 task들을 구분하는 token을 이용해서, 각 state에 대한 end token이 나오는 것에 따라 처리를 수행
        - 결과
        - 결론
    - `Recursive Template-based Frame Generation for Task Oriented Dialog`
        - [논문 링크](https://assets.amazon.science/9d/03/07849f83482cb45634336f1813ff/scipub-1396.pdf)
        - 발행일: 2020
        - 목적
        - 데이터셋
        - 모델 설계
        - 학습
        - 결과
        - 결론
    - `End-to-End Neural Pipeline for Goal-Oriented Dialogue Systems using GPT-2`
        - [논문 링크](http://ailab.kaist.ac.kr/papers/pdfs/HLJK2020-ACL.pdf)
        - 발행일: 2020
        - 목적
        - 데이터셋
        - 모델 설계
        - 학습
        - 결과
        - 결론
    - `End-to-End Task-oriented Dialog System through Template Slot Value Generation`
        - [논문 링크](http://www.interspeech2020.org/uploadfile/pdf/Thu-1-9-4.pdf)
        - 발행일: 2020
        - 목적
        - 데이터셋
        - 모델 설계
        - 학습
        - 결과
        - 결론
    - 결론
