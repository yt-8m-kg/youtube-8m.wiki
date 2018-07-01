[On datasets]
* [YouTube-8M: A Large-Scale Video Classification Benchmark](https://arxiv.org/pdf/1609.08675.pdf)
  * Label
    * 비디오의 중심 내용에 해당하는 label을 선정
    * 단순히 영상에 포함되었다고 label에 포함되지는 않음
    * ex> a video biking on dirt roads and cliffs
      * 정답: Mountaing Biking
      * 오답: Dirt, Road, Sky, ....
  * Dataset preprocessing
    * 프레임별로 디코딩: 1초당 1 프레임씩 샘플링 -> 최대 360초
      * motion 정보는 어느정도 사라졌다고 볼 수 있음
    * 디코딩된 프레임들을 각각 ImageNet에서 학습시킨 Inception Network로 feature를 뽑아냄 -> 초당 2048 dim
    * PCA(w/ whitening) + quantization으로 feature 압축 -> 초당 1024 dim
    * Video Feature
      * 전체 프레임의 평균, 표준편차, Top5 통계량(?)을 concat -> normalization
      * 어떤 형태인지 좀 더 조사 필요
* [MOE, OUTRAGEOUSLY LARGE NEURAL NETWORKS:THE SPARSELY-GATED MIXTURE-OF-EXPERTS LAYER](https://arxiv.org/pdf/1701.06538.pdf)
  * 하나의 MOE 레이어 안에 n개의 expert network를 두고 한개의 gating network가 example마다 어떤 expert를 어느정도로 활성화시킬지 결정.
  * gating network의 아웃풋은 softmax. 단 활성화시키지 않을 네트워크는 -inf 값을 줘서 softmax시 0으로 맞춤.
  * 논문의 실험에서는 수천개의 expert를 사용.
  * 이번 챌린지에서는 보통 수십개정도의 experts를 사용하는 것으로 보임.

[Video Classification]
* [Large-scale Video Classification with Convolutional Neural Networks - Andrej Karpathy, et al (2014)](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/42455.pdf)
* [Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer(MoE) - Noam Shazeer, et al (2017)](https://arxiv.org/pdf/1701.06538.pdf)
* [Action Recognition in Video Sequences using Deep Bi-Directional LSTM With CNN Features (2017)](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8121994)



[Bi-LSTM]

- https://ratsgo.github.io/natural%20language%20processing/2017/10/22/manning/

[Previous challenge papers]
* [#1 Learnable pooling with Context Gating for video classiﬁcation](https://arxiv.org/pdf/1706.06905.pdf)
  * learnable pooling
    * Frame 데이터를 합치는 방법
    * 대회에서 제공한 video 데이터셋은 average pooling을 적용한 것
    * NetVLAD, NetFV 등을 사용하면 differentiable해서 학습이 가능해짐
  * Context Gating
    * Y = tf.multiply(tf.sigmoid(tf.matmul(W, X) + b), X)
    * feature간 연관성 학습 가능
    * classification 레이어에서 사용하면 output label간의 연관성도 학습가능
    * 이 팀은 audio, video feature를 합친 후, 그리고 classfication 에서 사용함
* [#3 Temporal Modeling Approaches for Large-scale Youtube-8M Video Understanding](https://arxiv.org/pdf/1707.04555.pdf)
  * 2-Stream Sequence Model
    * Audio, RGB 각각 Bidirectional Model with Attention으로 학습 후 concat
  * Temporal Residual Neural Network
    * Temporal ResCNN 이라는 기법을 활용해서 concat(Audio, RGB)한 프레임 데이터를 임의의 길이(1024)의 temporal feature 변환.
    * 이렇게 변환한 feature를 아래 소개할 Sequence Model의 input으로 활용
  * Fast-Forward Sequence Model
    * 7-depth 의 LSTM/GRU 레이어 구성
    * Fast-Connection이라는 layer를 LSTM/GRU의 depth 사이에 위치시킴
    * FC는 7-depth의 LSTM/GRU를 전부 거치지 않고 건너뛸 수 있도록 하는 역할로 학습
* [#4 Aggregating Frame-level Features for Large-Scale Video Classification](https://static.googleusercontent.com/media/research.google.com/en//youtube8m/workshop2017/c03.pdf)
  * RNN
    * Bidirectional vanilla RNN/LSTM/GRU 사용
    * 비디오의 중간부분이 중요한 내용을 담고 있을것이라는 판단 하에 인풋 프레임을 반으로 나눠서 각각을 Bidirectional RNN으로 학습하고 결과를 concat하는 방법도 사용. (이 방법으로 약간의 성능 향상 이룸.)
    * Frame의 변화 양샹을 캐치하기위해 프레임간의 차이를 인풋으로 하는 모델도 사용.
  * NetVLAD
    * Frame 레벨의 feature들을 합쳐서 Video 레벨의 feature로 만드는 기법
    * RNN 보다 연산량이 적음.
  * Ensenble
    * Intramodel: 한 개의 모델을 학습할 때 epoch 중간중간 모델을 저장. 저장된 모델들 간의 앙상블 구성.
    * Intermodel: 여러가지 다른 종류의 모델들을 앙상블로 구성.