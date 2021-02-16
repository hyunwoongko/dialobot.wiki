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

- 대화 스크립트가 주어지고, 이에 대한 Dialogue State를 반환하는 태스크

#### 1.1.2. WOZ (Wizard of Oz)



