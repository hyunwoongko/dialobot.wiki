## Slot2Response

```
TOD가 단순 chit-chat보다 어려운 문제일 수 있을 것 같다.   
기존 chit-chat에서 가장 부재되어 있는 존재가 memory라고 생각하는데,
TOD가 가능해지려면 반드시 DB형태의 memory가 필수로 필요하다.   
또한 모든 domain에 대한 slot을 사전에 정의하는 것은 불가능할테고, 양질 + 다수의 데이터셋을 구축하는 것 역시 불가능할 것이다.   
따라서.. dynamic하게 변하는 memory혹은 slot에 따라 문장을 유연하게 생성 <- 생성모델이 필수하고..
few-shot learning 혹은 controllable generation이 필요...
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
             - ![](data:image/png;base64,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)
        - 학습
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
