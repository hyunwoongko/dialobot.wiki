## On Calibration of Modern Neural Networks
Chuan Guo, Geoff Pleiss, Yu Sun, Kilian Q. Weinberger ; Proceedings of the 34th International Conference on Machine Learning, 70:1321-1330, 2017.

## 1. Introduction
- confidence는 모델이 어떤 값을 예측했을 때 그 예측에 얼마나 확신을 가지는지이고, accuracy는 모델이 어떤 값을 예측했을 때 그 값이 얼마나 정확한지를 나타내는 지표
- 보통 이 confidence가 일정 threshold를 넘어가면 그 값을 사용하는 방식
- 현실에서 결정을 내리는 시스템에서 분류 모델은 정확도도 중요하지만 틀릴 수 있는 확률이 어느정도인지도 같이 제시를 해주는게 중요하다
    - 자율주행차에서 앞에 사람이 있는지 방해물이 있는지 탐지하는데 이걸 확실하게 예측할 수 없으면 이걸 알려줘야 확실치 않은 경우에 다른 센서들 출력도 확인을 해서 결정을 한다
    - 암을 진단하는데 암인지 아닌지 확실치 않으면 의사한테 결정권을 넘겨주던지 해야한다
- 그래서 이 confidence를 더 신뢰할 수 있게 하기 위해서 calibrated confidence를 사용하는데, Calibration이란 모형의 출력값이 실제 confidence를 반영하도록 만드는 것을 말하고, 단어 자체는 해당 논문에서 쓰이는 맥락으로 번역을 해보면 맞추다, 조정하다 정도로 해석할 수 있을 것 같습니다

## 2. Definitions
- supervised multiclass classification with neural network 대상
![스크린샷, 2021-02-24 17-27-51](https://user-images.githubusercontent.com/24715877/108971432-a7284080-76c5-11eb-8835-ef95c87d41fb.png)
- accuracy와 confidence를 각각 위 식의 좌변과 우변의 근사치로 쓸 수 있는데, 두 값이 서로 완벽하게 같으면 calibrated 된 것
### Reliability Diagram: 모델 calibration을 시각화해주는 표현방식
![스크린샷, 2021-02-24 17-30-21](https://user-images.githubusercontent.com/24715877/108971808-08501400-76c6-11eb-91df-f7ee91250442.png)
### Expected Calibration Error (ECE): scalar summary statistics of calibration
![스크린샷, 2021-02-24 17-32-04](https://user-images.githubusercontent.com/24715877/108972021-40efed80-76c6-11eb-96fd-42df5eb60989.png)
- 예측을 M개로 쪼개서 각각의 bin들의 가중 평균을 구함
- acc와 conf의 차이가 calibration gap
### Maximum Calibration Error (MCE): confidence와 accuracy의 차이를 줄이려는 목적
- 모든 bin(예측을 M개의 bin으로 쪼갬)들 중에서 calibration gap이 가장 큰 bin
- ECE는 모든 gap의 가중평균
### Negative log likelihood: 딥러닝에서의 cross entropy loss

## 3.  Observing Miscalibration
인과관계를 보일수는 없지만 increased model capacity와 lack of regularization으로 인해서 miscalibration이 심해지는 현상을 확인할 수 있다.<br>
![Image 2021-02-24 at 9 25 PM](https://user-images.githubusercontent.com/24715877/109000296-dbf8bf80-76e6-11eb-8cc2-30d0a6c9fca6.jpg)<br>
### Model capacity
model의 depth와 width를 더 키우면 학습이 더 잘 일어나고 분류도 잘 시키지만 model calibration에는 오히려 안좋은 영향을 미친다. ECE 값이 커지고 NLL 값이 작아져서 결과적으로 overconfident하게 학습이 이뤄진다.
### Batch Normalization
batch normalization은 배치별 feature를 정규화시켜주는데에 사용되는데 Batch Normalization이 모델 예측에서 정확히 어떻게 영향을 미치는지는 알 수 없지만 Batch Normalization을 사용함으로써 miscalibrate가 일어나는 성향이 있다는 것을 확인할 수 있다.
### Weight decay
regularization은 과적합을 방지하기 위해 필요하다고 제안되는 방법으로 특히 model capacity가 커질수록 더 필요한데, batch normalization을 통해서 어느정도 regularization 효과를 볼 수 있기 때문에 과거에 비해서 작은 weight decay를 사용하는데, 이렇게 작은 weight decay를 사용하는 것이 calibration에는 안좋은 영향을 미친다.
optimal accuracy를 찍고 나서도 regularization을 추가할수록 calibration은 점점 향상된다.
### NLL
NLL을 통해 model calibration을 간접적으로 측정할 수 있는데, 학습을 해보면 NLL과 accuracy 사이에 disconnect이 일어나는 것을 알 수 있다(이 부분은 잘 이해하지 못함)<br>
![Image 2021-03-01 at 11 28 PM](https://user-images.githubusercontent.com/24715877/109510931-e56a9900-7ae5-11eb-8e3d-cac071401357.jpg)<br>
위 그래프를 보면 epoch 250에서 에러랑 NLL이 확 떨어지는데 학습을 계속 진행하면 NLL에 대해서는 과적합이 일어나는 것을 확인할 수 있다. 그런데 이렇게 NLL에 대해서 과적합이 일어나는게 classification accuracy에는 오히려 더 도움이 된다.(calibration을 갈아넣고 classification 성능을 높임)

## 4. Calibration Methods
소개되는 모든 방식은 post-processing 방식이고, validation set을 필요로 한다. 
### 4.1 Calibrating Binary Models
binary setting에서는 모델의 출력 중에서 positive class의 confidence를 사용하는데, pi(yi=1이라고 예측할 확률)과 zi(네트워크의 로짓)이 있을 때 pi는 zi에 sigmoid 함수를 적용한 값이고, yi, pi, zi를 통해 calibrated probability인 qi를 찾는 것
#### histogram binning: 모든 예측값을 M개의 bin으로 쪼개준 다음 bin마다 Score을 구하고 이 Score를 bin-wise squared loss를 최소화 하는 방식으로 선택한다
#### Isotonic regression: qi = f(pi)로 계산하는데 여기서 f는 f(pi)와 yi의 차이가 최소화되는 방식으로 계산한다
#### Bayesian Binning into Quantiles: histogram binning의 연장 (내용 추가)
#### Platt scaling: 예측값을 logistic regression model의 feature로 사용 -> a*zi + b에서 a,b를 validation set에 대해 NLL을 최소화 시키는 방식으로 학습
### 4.2 Extension to Multiclass Models
binary calibration method를 multiclass setting으로 확장시키는 방식은 K multiclass를 one-verses-all problem으로 처리하는 것인데 k=1,...,K이고 yi=k일 때의 레이블을 1로 뒀을 때 각각의 k에 대한 calibration model을 구할 수 있다. 
#### Matrix and vector scaling
zi가 softmax 이전의 logit 벡터라고 했을 때 Matrix scaling은 각각의 zi에 대해 (Wzi+b)로 선형변환을 해주고, 여기서의 W와 b는 validation set에 대한 NLL에 대해 최적화시킨다. K가 커지면 vector scaling을 위해 W를 대각행렬로 제한한다.
#### Temperature scaling
Platt scaling의 확장으로 0보다 큰 T라는 스칼라 변수를 사용한다.<br>
![Image 2021-03-02 at 12 58 AM](https://user-images.githubusercontent.com/24715877/109523258-7e9fac80-7af2-11eb-8c81-11a619565ca6.jpg)<br>
T는 temperature의 t로 softmax를 soften한다. 
<a href="https://gityunjae.github.io/study/2020/12/04/temperature/">temperature와 softmax</a>

![Image 2021-03-02 at 11 13 PM](https://user-images.githubusercontent.com/24715877/109661163-0813b500-7bad-11eb-9b2a-54ac6e4a7399.jpg)

여기서는 nn.MulConstant를 사용해서 temperature scaling을 구현