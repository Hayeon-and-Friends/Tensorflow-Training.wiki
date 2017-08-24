# 1. Document trick with slash in scope names #1374

## 1. issue 의 내용

    https://github.com/tensorflow/tensorflow/issues/1374

    file:///C:/Users/%EC%B0%A8%EC%98%81%EC%A1%B0/Desktop/%EB%84%A4%ED%94%84%ED%94%8C%EC%A0%9D/issue1374.PNG

    tf.name_scope에 대한 문서는 범위의 이름이 '/'로 끝나는 경우 어떤 일이 발생하는지에 대한 설명이 부족하다. 

    이름이 '/'로 끝나는 것은 동작이 다르기 때문에 범위 이름을 자동으로 구별하지 못하는 것은 중요한 부분임. 

    때로는 이전에 만든 범위를 다시 입력하기 원하기 때문에 이에 대한 설명 기술이 필요함. 


## 2. tf.name_scope

    https://tensorflowkorea.gitbooks.io/tensorflow-kr/content/g3doc/how_tos/graph_viz/

    (그래프 사진)

    tensorflow 그래프는 수천개에 이르는 많은 노드를 가질 수 있다.

    한 눈에 쉽게 보거나 보통의 그래프 도구를 이용해 그리기에는 너무 많은 수이다. 

    그래서 변수의 이름을 그룹으로 묶어서 (name scoping) 계층화하는 방법을 간단하게 표현하는 방법

    즉, 처음에는 계층의 최상단에 있는 이름들만 보여진다. 

    (코드 사진 1)


    시각화를 거친 뒤에 이 세가지 연산자들은 세부 내용은 그대로 유지된 채, 라벨이 붙은 노드가 된다.

    (노드 펼치기 - 오른쪽 상단의 주황색 + 표시 클릭 / 서브노드 보기 - 노드 더블클릭 )

    (사진 2)

   
## 3. tf.name_scope 필요성

    노드를 이름 범주(name scope)로 묶는 것은 읽기 쉬운 그래프를 만들 때 중요하다.

    모델을 만들 때 이름 범주화를 이용하면 시각화된 결과를 제어하기 좋다.

    이름 범주(name scope)를 잘 쓰면 시각화가 잘 된다.
    

    

    
## 4. 문서

    tensorflow 문서 한글 번역판 : https://tensorflowkorea.gitbooks.io/tensorflow-kr/content/g3doc/how_tos/graph_viz/

    문서에 'How to / 그래프 시각화 / 이름 범주화와 노드' 에 있다. 

    * 텐서보드(Tensorboard)
      : 텐서플로우를 이용한 계산과정을 쉽게 이해하고, 디버깅하고, 최적화하는 시각화 툴이다. 


## 5. 질문의 의미
    
    이전 범위를 다시 입력하기를 원한다는 것이 무슨 뜻인지 잘 모르겠다. 

    사용 예시를 더 봐야 알 것 같다. 



## 6. 사용 예시


    http://solarisailab.com/archives/710

    
    