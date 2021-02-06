kochat 주간 회의 (2021.02.03)

multi-lingual model 관련
- 한국어를 먼저 개발하고 확장을 해나가는 편이 좋지 않을까?
- multi model로 한국어를 학습해도, 한국어 특화 모델과 크게 성능차이가 없을 것 같다.
- 우리가 공유하는 것은 '챗봇 빌더' 이기 때문에, 모델 자체는 멀티 링구얼로 제공을 하는 것이 더 적절할 것 같음 --> 사용자가 원하는 언어에 따라서 자유롭게 fine-tuning 가능
- 물론 demo는 1-4가지 언어만 제공하는 것으로 (한국어만, 혹은 한중일영)
- multi-lingual model은 워낙 vocab size가 크다보니까 embedding layer도 크고 model size도 크지 않을까요? --> mBART의 vocab를 1/5로 pruning했을 때, 성능이 떨어지지 않았습니다. embedding layer pruning이라 오히려 성능이 올랐습니다.
- 관련해서는 현웅님께서 추후에 공유하실 예정
- slot2response? -> {평가: 3성, 위치: 서울, 메뉴: 일식} -> 추천 레스토랑은 000입니다.
- generation 관련, mBART와 Transformer와 성능 차이가 크게 안날 수도 있으니 검토가 필요하다.
- 공유하는 모델은 demo로 만든 모델을 공유


아래 항목들, 권장사양이 v100 16gb 이럴 수 있으니,
모델을 최대한 가볍게 만들어서 공유하자!

- sshleifer, encoder-decoder 를 다양하게 조절하며 distill 실험을 수행. 해당 부분 리뷰하자
- magnitude pruning 방식은 어떤가? -> 함께 해보면 될 듯
- quantization, torch lighting 사용하면 쉽게 가능
- ternaryBERT -> 소수점을 아예 버리고 1과 0으로 만든 bert (https://arxiv.org/abs/2009.12812)
- Fastformers를 리뷰해서 따라해보는 것도 좋을 것 같습니다.
- ONNX -> tf체크포인트.. torch 체크포인트.. 이를 onnx 체크포인트로 바꾸는 것.
- 예를 들어 Linear -> relu network를 LinearReLU 로 체크포인트를 수정해주고, 속도를 더 향상시켜줌
- 해당 모델로 fine-tuning도 가능
- FastSeq --> inference속도가 3-8배 까지도 빨라지는 개꿀 라이브러리
- import fastseq 넣으면 그냥 빨라짐;;;; 해보자
- hydra: configuration 관리 tool. 이번에 써보자~

--------

해야할 일
1. slot2response 방안에 대해서 좀 더 고민해볼 것..
2. NLU 문헌 조사가 필요함 -> 발표 말고 wiki에 정리해서 다음 모임까지 작성해오기
    - open domain QA & nlpprogress.com/english/question_answering + QA데이터 입출력 포맷 검토 -> 윤재님 & 현웅
    - joint BERT & intent classification 관련 논문 -> 환석님 & 현웅
3. nlg
    - slot2response 관련 background -> 성현 & 현웅
    - paraphrase generation 데이터셋 & 모델(언어모델 뿐만 아니라.. 특화 된 모델!) 조사-> 영윤 & 현웅
4. 모델 경량화
    - 수영
5. FE 팀
    - 템플릿 선정 필요
    - 대쉬보드 만들기