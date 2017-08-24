# Make activation function support sparse tensors#5920

![issue](https://user-images.githubusercontent.com/22078438/29652540-d9b4d2e2-88e0-11e7-8ef4-8857efbcf9b2.PNG)

문제의 의미

    Input features는 정규화가 필요한데, 어떤 normalization function이 내가 하고자 하는 model에 가장 최적화 된 것인지 알 수 없다.
    그래서 activation function을 input에 맞춰서 적용시킨다. 현재는 sparse tensor가 지원되지 않는다. 이 변화는 쉽게 할 수 있을 것이다.

# Sparse Tensor

![sparse](https://user-images.githubusercontent.com/22078438/29652757-e27e2c9c-88e1-11e7-9d14-3b60f0eded32.png)

    SparseTensor를 사용하게 되면 아래에 보이는 '0'이 들어간 matrix를 쓰지 않아도 표현할 수 있음.

# 명준이 이해한 것

![result](https://user-images.githubusercontent.com/22078438/29652803-1e0847ca-88e2-11e7-8c79-e86c4c1654f2.PNG)

    TensorFlow Document를 보면 SparseTensor가 지원된다고 적혀있어서 사실 질문의 의미를 정확하게 이해하지는 못했습니다.
![test](https://user-images.githubusercontent.com/22078438/29652884-83dc6310-88e2-11e7-98d4-ea5406468c6d.PNG)
간단하다고 말을 했었는데, 간단하지만은 않은 것 같습니다.


# comments

    해당 링크에 들어가면 SparseTensor 를 지원한다고 나와있다. 

    issue 작성자가 나와있는대로 코드를 작성한 것이 맞는지, 또 질문의 의도가 정확하게 무엇인지 물어보는

    comments를 남겼다.

   ![answer](https://user-images.githubusercontent.com/24525655/29654771-877fdba8-88e9-11e7-82e5-251da7e1e802.PNG)
   