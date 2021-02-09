## Slot2Response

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
          2. Schema guided approach -> 특정 schema를 설명하는 문장을 생성
          3. Slot에 대한 적은 수의 template를 정의 -> 발화 생성에 사용
        - 데이터셋
          1. Shema-Guided dialogue dataset ([논문 링크](https://arxiv.org/abs/1909.05855), [데이터 링크](https://github.com/google-research-datasets/dstc8-schema-guided-dialogue))
             - 20k annotated multi-domain, tod conversations (사람과 virtual assistant 간의 대화임)
             - 은행, 약속, 여행, 날씨 등 20개 도메인에 대한 대화 데이터
             - intent, slot filling, dialogue state tracking, policy limitation learning(?이건 뭘까요), 답변 등이 tagging
        - 모델 설계     
           ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS_dZhOvsAmLWOQ_3IvmCnmeqi5VbR7Nfya2w&usqp=CAU)    
   
           (1) Policy module로써, 사용자 발화에 대한 action 응답을 출력  
           (2) 간단한 template기반으로 각 action을 자연어 발화로 변환   
           (3) T-5 모델에서 최종 답변 생성!   
        - 학습
        - 결과
        - 결론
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
        - 데이터셋
        - 모델 설계
        - 학습
        - 결과
        - 결론
    - `A Simple Language Model for Task-Oriented Dialogue`
        - [논문 링크](https://arxiv.org/pdf/2005.00796.pdf)
        - 발행일: 2020
        - 목적
        - 데이터셋
        - 모델 설계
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
