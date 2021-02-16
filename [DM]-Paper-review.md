# Dialogue Management?
<img src="https://user-images.githubusercontent.com/38183241/108054949-ab83a680-7092-11eb-8c1f-7fc060ce43ef.png" width=900>

- NLU → DM → NLG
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

## Dialogue State Tracking
![image](https://user-images.githubusercontent.com/38183241/108056115-374a0280-7094-11eb-9526-f7306fb5d814.png)

- **여러 턴에 걸친 대화에서 Dialogue State (Slot)을 유지 및 관리하는 태스크**
- 가령 첫번째 턴에서 User가 `price="cheap"`이라는 정보를 입력해서 **state가 업데이트** 되었음.
- 그 뒤에 User가 `food="thai"`, `area="centre"`라는 정보를 제공하여 **state가 업데이트** 되었음.
- 최종적으로 `state = inform(price="cheap", food="thai", area="centre")`라는 **state가 완성됨.**

<br><br>



