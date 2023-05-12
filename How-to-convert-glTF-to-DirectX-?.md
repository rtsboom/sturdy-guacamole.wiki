![image](https://github.com/yudaegam/sturdy-guacamole/assets/61501369/7183b14d-1b64-450f-9bee-30ac646129dd)

위의 일러스트레이션에서 Scene - Node - Mesh 로 이어지는 관계도는 이상적이다.  
Accessor 라는 개념은 glTF 문서의 크기를 줄이는데는 효과적이다. 그러나 어플리케이션에서 Accessor 개념을 구현하는 것은 효과적이지 못하다.  
그러므로 위의 일러스트레이션에서 Accessor 로 이어지는 모든 연관을 단절한다.  
즉 Mesh, Skin, Animation 은 스스로 정보를 가지며, Accessor 라는 개념은 구현하지 않는다.  

예를 들어 animation_sampler 를 구현한다고 생각해보자. 
animation_sampler_input 은 time stamp 이다. 예를 들어 (0.0, 0.25, 0.5, 0.75, 1.0)  
따라서 하나의 accessor 를 여러번 참조하게 될 가능성이 높다.
그러나 animation_sampler_output 은 서로 다른 accessor 를 한 번씩만 참조할 것이다.
```json
 "samplers": [
                {
                    "input": 5,
                    "output": 6
                },
                {
                    "input": 5,
                    "output": 7
                },
                {
                    "input": 5,
                    "output": 8
                }]
```

따라서 animation_sampler_input 은 값을 그대로 복사하여 저장하지 않고,
아래와 같은 맵을 만든다. 혹은 sparse set 같은 자료구조도 고려해볼 수 있다.
```c++
std::unordered_map<unsigned int, std::vector<float>> animation_sampler_input_map
```

그리고 animation_sampler_input 은 map 의 key 값인 accessor_id 를 저장하도록 한다.  

## How to handle Accessor?
위의 일러스트레이션에서 Accessor - Buffer View - Buffer 로 이어지는 관계도는 상당한 골칫거리다.  
그 이유는 아래와 같다.
1. d3d11 에는 index buffer view, vertex buffer view 라는 개념이 없다.
1. d3d11 의 input layout 에 대응하는 개념이 glTF 에 없다.
1. d3d11 의 byte offset 은 glTF 의 byte offset 과 적용되는 방식이 다르다.



