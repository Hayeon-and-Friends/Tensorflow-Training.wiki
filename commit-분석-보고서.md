 ## 1. TPUConfig에 shard_dimensions 추가 
 

https://github.com/tensorflow/tensorflow/commit/f911e7b055988699f5facf7efe33363726a71183#diff-d37d5b2255f011802d99ab21212fe055L51

 대부분의 CPU 기반 입력 파이프 라인 이미지 연산은 텐서 레이아웃 NHWC에서 작동합니다. 

 이것은 CPU에 대해서는 가장 합리적이지만, 다른 장치를 이용한 더 나은 방법이 있습니다.
 
 이 변경으로 인해 장치에 공급하기 전에 CPU에서 레이아웃 변경을 수행 할 수 있습니다.

 이 변경으로 인해 자동 샤딩을 지원하면서 비 배치 주요 이미지 레이아웃을 채택 할 수 있습니다. 

 이것은 때때로 이미지 입력과 시간 지정 명령이 필요한 RNN 모두에 유용합니다.

 ## 2. try-except 추가

https://github.com/tensorflow/tensorflow/commit/f82e6273e0868b1e1aa51a783aa2676a268b2f55

 특정 상황에 대해서 coordinator가 돌아가고 있는 모든 threads를 죽이지 않도록 try-except부분을 추가하여 session.close() 해준다.

## 3. 라즈베리 파이용 CI 빌드 스크립트 만들기

https://github.com/tensorflow/tensorflow/commit/f9a81ca2f97b5ae3155626f5157d4ecb0ab0a679

