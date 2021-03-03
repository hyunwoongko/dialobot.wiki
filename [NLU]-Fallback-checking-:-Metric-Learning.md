# 1. Metric Learning이란?

- 데이터를 쉽게 구분하기 위해 적절한 거리함수(distance Function)를 가지고 데이터를 Embedding 시키는 학습 방법이다.

    ![1](https://user-images.githubusercontent.com/47970983/108853439-13edfd00-762a-11eb-95f0-8127c47da688.png)

[출처](https://untitledtblog.tistory.com/164)

# 2. Loss Function

![2](https://user-images.githubusercontent.com/47970983/108853467-18b2b100-762a-11eb-8d9d-00dcbfa8c988.png)

[출처](https://blog.est.ai/2020/02/메트릭러닝-기반-안경-검색-서비스-개발기2/)

## 2-1. cross entropy loss

- entropy란 불확실성의 척도로, 쉽게 말하자면 어떤 데이터가 나올지 예측하기 어려운 정도라고 보시면 됩니다.
- 예를 들어 동전이 앞면과 뒷면이 나올 확률은 1/2이고, 주사위의 각 면이 나올 확률은 1/6입니다. 이를 Entropy로 계산을 하면 다음과 같습니다.

![3](https://user-images.githubusercontent.com/47970983/108853466-18b2b100-762a-11eb-9b7c-c751dd3c449d.png)

[출처](http://melonicedlatte.com/machinelearning/2019/12/20/204900.html)

- 주사위의 Entropy 값이 더 크며, 이는 주사위의 불확실성이 더 크다는 의미입니다.
- 위의 경우에는 실제 분포의 확률을 알고 있지만, 현실에서는 **실제 분포의 확률을 모르는 상태에서 경험적으로 얻은 분포를 가지고 불확실성을 구하는 방법이 바로 Cross Entorpy loss** 입니다.

![4](https://user-images.githubusercontent.com/47970983/108853463-181a1a80-762a-11eb-9cd8-21938d0fa954.png)

- 위 식의 의미를 풀어서 살펴보면 실제 환경의 값 q와 예측값 p를 모두 알고 있을 때(머신러닝의 경우 학습 시→ 예측 데이터와 Target 데이터가 모두 포함하고 있으니깐) 예측한 확률과 실제 확률을 cross Entropy에 적용할 수 있습니다.
- 요약하자면 **실제 값과 예측값의 차이를 줄이기 위한 엔트로피** 입니다!

## 2-2. Contrastive loss

- 이진 분류에 이용될 수 있는 loss function으로, 각각의 tuple data (x_{i}, x_{j}, y_{ij})에 대하여 다음과 같이 정의 합니다.

![5](https://user-images.githubusercontent.com/47970983/108853460-17818400-762a-11eb-8a1a-d8f9425df1a7.png)

- y_ij x_i와 x_j가 같은 클래스일 때 1, 다른 클래스일 때 0입니다.
- 하이퍼 파라미터 a 는 x_i가 x_j가 다른 클래스일 떄, a이상의 거리를 갖도록 제한합니다.
- 동일한 클래스 여부에 따라 손실함수에 변하는 특징을 가집니다.

→ 그러나 **우리 모델은 이진분류가 아니므로 사용 불가능**

## 2-3. Triplet loss

- Contrastive loss를 Multi label에서 학습하기 위해 만들어진 loss
- Contrastive loss는 x_i, x_j로 구성되었다면, Triplet loss는 anchor, positive sample, negative sample로 구성됩니다.
    - anchor : 주어진 데이터셋에서 선택된 데이터 → $x_i$
    - positive sample : anchor와 동일한 클래스를 가진 데이터 → $x_{i,p}$
    - negative sample : anchor와 다른 클래스를 가진 데이터 → $x_{i,n}$
    - 여기서 ps, ns는 random sampling을 기반(다른 sampling도 존재)으로 합니다.

![6](https://user-images.githubusercontent.com/47970983/108853457-17818400-762a-11eb-9dc0-0e95eeb24642.png)


- ex) positive와 거리가 멀고, negative와 가까우면, Loss 값은 크게 나옴
- ex2) positive와 거리가 가깝고, negative와 멀면, Loss값이 낮게 나옴
- 성능이 좋아서 2015, 2016년도에 많은 모델에 사용됨

![triplet loss](https://user-images.githubusercontent.com/47970983/109800552-a9a80e80-7c60-11eb-89e2-91caae48b222.png)

## 2-4. Center loss

- Triplet loss가 성능은 좋은데 매번 샘플링을 선택해줌에 있어서 까다로움

![center loss formula](https://user-images.githubusercontent.com/47970983/109800748-ed027d00-7c60-11eb-9338-e7fd7ae6fb68.png)
- $c_{yi}$ : y_i class 의 센터
- $L_S$ : softmax Loss function
- λ : $L_S$와 $L_C$의 밸런스를 맞추기 위해 사용되는 Scalar
- 매번 샘플링하기 번거롭다 그냥 각 클래스들의 중심과의 거리를 비교해서 계산을 하자
- 그 결과 성능이 올라가고, 더 이상 샘플링이 필요 없어짐

![center loss](https://user-images.githubusercontent.com/47970983/109800568-b0cf1c80-7c60-11eb-811a-3c56074c4303.png)
***

## 2-5. Ring Loss

- paper : [https://arxiv.org/pdf/1803.00130.pdf](https://arxiv.org/pdf/1803.00130.pdf)

![9](https://user-images.githubusercontent.com/47970983/108853453-16e8ed80-762a-11eb-806b-531c28b2af8f.png)

![10](https://user-images.githubusercontent.com/47970983/108853451-16505700-762a-11eb-879f-456a01a8df6d.png)

- $F(x_i)$ : deep network feature for the sample $x_i$
- R : the target norm value which is also learned
- λ : loss weight
- m : batch size

## 2-6. Large margin Cosine Loss (cosface)

- paper : [https://arxiv.org/pdf/1801.09414.pdf](https://arxiv.org/pdf/1801.09414.pdf)
- [https://ml.starall.kr/2](https://ml.starall.kr/2)
- 정답 class 중심까지의 거리를 계산할 떄 margine을 주어 더 혹독하게 모델을 훈련시키는 방법
    - "동일 클래스 내에서는 더 잘 모여있고, 다른 클래스와는 더 멀리 떨어지게"
    - 만약 다른 클래스라면 비슷한 값이라도 최소 m 만큼의 거리를 유지하도록 학습

![11](https://user-images.githubusercontent.com/47970983/108853449-16505700-762a-11eb-9b1c-5683cdcd29ba.png)

- 초록색 : 클래스 1, 빨강색 : 클래스 2, 회식 : margin
- NSL : Normalized version of Softmax Loss
- A-Softmax : Angular softmax

![12](https://user-images.githubusercontent.com/47970983/108853447-15b7c080-762a-11eb-9a85-07f160fef0e2.png)

## 2-7. Triplet Entropy Loss

- [https://arxiv.org/pdf/2012.03775v1.pdf](https://arxiv.org/pdf/2012.03775v1.pdf)

![13](https://user-images.githubusercontent.com/47970983/108853445-151f2a00-762a-11eb-9e7c-2b90edd37798.png)

![14](https://user-images.githubusercontent.com/47970983/108853442-151f2a00-762a-11eb-80c2-72d421e87e3c.png)

![15](https://user-images.githubusercontent.com/47970983/108854268-06854280-762b-11eb-85ad-b81060fe297c.png)