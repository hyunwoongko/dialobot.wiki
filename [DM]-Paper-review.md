# Dialogue Management?
<img src="https://user-images.githubusercontent.com/38183241/108054949-ab83a680-7092-11eb-8c1f-7fc060ce43ef.png" width=900>

- NLU → **DM** → NLG
- NLU
  - Slot Filling
  - Intent Classification
  - Entity Recognition
- DM
  - Dialogue State Tracking
  - Dialogue Policy
- NLG
  - Response Generation
<br><br>

## 1. Dialogue State Tracking
![image](https://user-images.githubusercontent.com/38183241/108056115-374a0280-7094-11eb-9526-f7306fb5d814.png)

- **여러 턴에 걸친 대화에서 Dialogue State (Slot)을 유지 및 관리하는 태스크**
- 가령 첫번째 턴에서 User가 `price="cheap"`이라는 정보를 입력해서 **state가 업데이트** 되었음.
- 그 뒤에 User가 `food="thai"`, `area="centre"`라는 정보를 제공하여 **state가 업데이트** 되었음.
- 최종적으로 `state = inform(price="cheap", food="thai", area="centre")`라는 **state가 완성됨.**
- 중간에 엔티티 항목이 변경될 수도 있기 때문에 대화의 맥락을 파악해야 함.


<br><br>

### 1.1. DST Dataset
#### 1.1.1. DSTC (Dialogue State Tracking Challenge)
![image](https://user-images.githubusercontent.com/38183241/108057549-200c1480-7096-11eb-8944-989a6e2c0a50.png)

- 전체 대화 스크립트가 입력으로 주어지고, 이에 대한 Dialogue State를 반환하는 태스크임.
- **논의할 사항 : 유저가 DST 기능을 챗봇 빌더에서 쓰려면 Dialogue 전체를 입력해줘야 한다. → 너무 번거롭다.**

#### 1.1.2. WOZ (Wizard of Oz)
![image](https://user-images.githubusercontent.com/38183241/108062412-1b972a00-709d-11eb-91c7-398796109537.png)

- 마찬가지로 대화 스크립트가 주어지고 이에 대한 Dialogue State를 반환하는 태스크. 
- Span에 대한 Annotation 정보가 추가되어 있음 (start / end 포지션 등)

### 1.2. DST Model
#### 1.2.1. BERT-DST (Span Prediction)
![image](https://user-images.githubusercontent.com/38183241/108062538-46817e00-709d-11eb-8b1a-9480d91bcfb6.png)

- CLS 토큰으로 None / Don't care / Span 을 예측. 관련 entity가 입력에 있는지 없는지를 예측.
- 각 토큰의 위치에서 출력되는 representation에 2개의 softmax regressor를 달아서 start(주황)와 end(파랑)를 예측하게 함.
- 만약 CLS 토큰이 Span이라고 분류했다면, start(주황) 중 가장 높은 score를 나타낸 부분이 start, end(파랑) 중 가장 높은 score를 나타낸 부분이 end가 됨.

<br><br>

#### 1.2.2. A SIMPLE BUT EFFECTIVE BERT MODEL FOR DIALOG STATE TRACKING ON RESOURCE-LIMITED SYSTEMS (Classification)
![image](https://user-images.githubusercontent.com/38183241/108064853-96157900-70a0-11eb-8249-730dd9869eb8.png)

- User, System Utterance를 입력하는 것은 기존과 동일. 그러나 Candidate를 함께 입력해서 분류문제로 DST를 품.
- 오른쪽 세그먼트에 Food=Chinese, Food=Australian, Food=Korean 등 모든 Candidate에 대해 인퍼런스 함 (엄청 느릴듯)
- 결과적으로 CLS 토큰에서 뽑힌 Regression score가 최소 0.5 이상이라면, 해당 Candidate가 추출되었다고 판단함.




