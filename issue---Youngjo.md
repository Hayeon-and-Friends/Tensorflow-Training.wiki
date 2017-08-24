# 1. Document trick with slash in scope names #1374

## 1. issue 의 내용

    https://github.com/tensorflow/tensorflow/issues/1374

   ![issue1374](https://user-images.githubusercontent.com/24525655/29650784-07b02a92-88d8-11e7-9b12-546a057b7089.PNG)

    tf.name_scope에 대한 문서는 범위의 이름이 '/'로 끝나는 경우 어떤 일이 발생하는지에 대한 설명이 부족하다. 

    이름이 '/'로 끝나는 것은 동작이 다르기 때문에 범위 이름을 자동으로 구별하지 못하는 것은 중요한 부분임. 

    때로는 이전에 만든 범위를 다시 입력하기 원하기 때문에 이에 대한 설명 기술이 필요함. 


## 2. tf.name_scope

    https://tensorflowkorea.gitbooks.io/tensorflow-kr/content/g3doc/how_tos/graph_viz/

   ![graph2](https://user-images.githubusercontent.com/24525655/29651286-ff624336-88da-11e7-8d69-7e53c8929f90.PNG)

    tensorflow 그래프는 수천개에 이르는 많은 노드를 가질 수 있다.

    한 눈에 쉽게 보거나 보통의 그래프 도구를 이용해 그리기에는 너무 많은 수이다. 

    그래서 변수의 이름을 그룹으로 묶어서 (name scoping) 계층화하는 방법을 간단하게 표현하는 방법

    즉, 처음에는 계층의 최상단에 있는 이름들만 보여진다. 

   ![name_scope1](https://user-images.githubusercontent.com/24525655/29650809-2be59460-88d8-11e7-97a1-e0d39a12de74.PNG)

    시각화를 거친 뒤에 이 세가지 연산자들은 세부 내용은 그대로 유지된 채, 라벨이 붙은 노드가 된다.

    (노드 펼치기 - 오른쪽 상단의 주황색 + 표시 클릭 / 서브노드 보기 - 노드 더블클릭 )

    (사진 2)

   ![name_scope2](https://user-images.githubusercontent.com/24525655/29651105-d7050bea-88d9-11e7-872e-1d91c43d243d.PNG)

   
## 3. tf.name_scope 필요성

    노드를 이름 범주(name scope)로 묶는 것은 읽기 쉬운 그래프를 만들 때 중요하다.

    모델을 만들 때 이름 범주화를 이용하면 시각화된 결과를 제어하기 좋다.

    이름 범주(name scope)를 잘 쓰면 시각화가 잘 된다.
    

    

    
## 4. 문서

    tensorflow 문서 한글 번역판 : https://tensorflowkorea.gitbooks.io/tensorflow-kr/content/g3doc/how_tos/graph_viz/

    문서에 'How to / 그래프 시각화 / 이름 범주화와 노드' 에 있다. 

    * 텐서보드(Tensorboard)
      : 텐서플로우를 이용한 계산과정을 쉽게 이해하고, 디버깅하고, 최적화하는 시각화 툴이다. 



## 5. 사용 예시


    http://solarisailab.com/archives/710

    (구글이 기본 제공하는 데이터를 바탕으로 작성한 Tensorboard)

   ![tensorboard](https://user-images.githubusercontent.com/24525655/29651194-6587081e-88da-11e7-9332-7b622fb03c37.PNG)


   ![tensorboard1](https://user-images.githubusercontent.com/24525655/29651232-af89aee4-88da-11e7-88a5-4a6a7d91b482.PNG)


   ![tensorboard2](https://user-images.githubusercontent.com/24525655/29651201-719a6c0e-88da-11e7-9e02-2df4acaa05c1.PNG)

    
  

## 6. 질문의 의미
    
    이전 범위를 다시 입력하기를 원한다는 것이 무슨 뜻인지 잘 모르겠으나 
 
    위의 사용예시에서 

    본래는 
   
    with tf.name_scope("cost") as scope:
 	    cost = ....
	    cost_summ = ...
    
    이었지만 

    with tf.name_scope("cost/layer1") as scope:
	    X = ...
	    Y = ...
    으로 하고싶다는 것 같다. 

    이 방식이 원래 되는건지 알아보자

    안되면 다른 방식으로 해야한다고 말해주자. 



    질문자가 원하는 방식과 비슷한 코드를 발견했다. (출처 : http://solarisailab.com/archives/710 )

   ![code1](https://user-images.githubusercontent.com/24525655/29651388-7a746bf8-88db-11e7-9359-62fc9cd1cefc.PNG)

    많은 다른 코드를 찾아보았지만 범위의 이름에 '/'를 쓰는 코드를 찾지 못했다. (일반적이지 않은 것 같다.)

    그래서 Tensorflow에서 documentation에 추가하지 않은 것 같다.
    
    원하는 방식으로 하고싶다면 위의 코드 방식으로 해야한다고 얘기해줘야하나 ? 

    
    tf.name_scope 에 /가 들어가면 실행은 되는지, 어떻게 되는지 확인해봐야 되는데

    개발환경을 구축하지 못해서 실행을 못해본다 .. 

    window에서 개발환경 구축이 잘 되지 않는다 . 

    '/'를 범위의 이름에 넣으면 실행이 되는건지 물어보기로 했다. 
