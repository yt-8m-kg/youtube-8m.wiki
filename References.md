[On datasets]
* [YouTube-8M: A Large-Scale Video Classification Benchmark](https://arxiv.org/pdf/1609.08675.pdf)
  * Label
    * 비디오의 중심 내용에 해당하는 label을 선정
    * 단순히 영상에 포함되었다고 label에 포함되지는 않음
    * ex> a video biking on dirt roads and cliffs
      * Label: Mountaing Biking
      * Not: Dirt, Road, Sky, ....
  * Dataset preprocessing
    * 프레임별로 디코딩: 1초당 1 프레임씩 샘플링 -> 최대 360초
      * motion 정보는 어느정도 사라졌다고 볼 수 있음
    * 디코딩된 프레임들을 각각 ImageNet에서 학습시킨 Inception Network로 feature를 뽑아냄 -> 초당 2048 dim
    * PCA(w/ whitening) + quantization으로 feature 압축 -> 초당 1024 dim
    * Video Feature
      * 전체 프레임의 평균, 표준편차, Top5 통계량(?)을 concat -> normalization
      * 어떤 형태인지 좀 더 조사 필요

[Video Classification]
* [Large-scale Video Classification with Convolutional Neural Networks - Andrej Karpathy, et al (2014)](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/42455.pdf)
* [Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer(MoE) - Noam Shazeer, et al (2017)](https://arxiv.org/pdf/1701.06538.pdf)
* [Action Recognition in Video Sequences using Deep Bi-Directional LSTM With CNN Features (2017)](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8121994)



[Bi-LSTM]

- https://ratsgo.github.io/natural%20language%20processing/2017/10/22/manning/