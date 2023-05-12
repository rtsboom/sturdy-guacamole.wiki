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
따라서 animation_sampler_output 은 값을 Buffer 로부터 복사하여 저장하고,  
animation_sampler_input 은 accessor_id 를 key 값으로 하는 맵을 만들어 저장한다. 혹은 sparse set 같은 자료구조도 고려해볼 수 있다.
```c++
struct AnimationSampler {
    std::vector<Vector4> animation_sampler_output{};
    unsigned int animation_sampler_input{};
    std::unordered_map<unsigned int, std::vector<float>> animation_sampler_input_map{};
}
```
## How to handle Accessor - BufferView - Buffer?
위의 일러스트레이션에서 Accessor - BufferView - Buffer 로 이어지는 관계도는 상당한 골칫거리다.  
그 이유는 아래와 같다.
1. d3d11 에는 index buffer view, vertex buffer view 라는 개념이 없다.
1. d3d11 의 input layout 에 대응하는 개념이 glTF 에 없다.
1. d3d11 의 byte offset 은 glTF 의 byte offset 과 적용되는 방식이 다르다.

이로 인해 glTF_Buffer 와 ID3D11Buffer 를 1:1 대응할 수가 없다.  
대신 glTF_BufferView 를 ID3D11Buffer 로 대응시킬 수 있다. glTF_BufferView 의 byteOffset 을 미리 적용시킨다고 생각하면 된다.  
또한 accessor_type 과 accessor_componentType 조합을 스위치나 조건문을 통해 `DXGI_FORMAT` 으로 변환한다.  
이는 `ID3D11DeviceContext::IASetIndexBuffer(...)` 함수와 `D3D11_INPUT_ELEMENT_DESC::Format` 에 대입한다.

## How to handle BufferView?
앞서 BufferView 를 ID3D11Buffer 로 대응시킬 수 있다고 하였다.  
이를 구체적으로 설명하겠다.  
glTF_BufferView 는 target 이라는 정보를 가지고 있다. 그리고 target 을 D3D11_BIND_FLAG 에 대응시킬 수 있다.
```c++
D3D11_BIND_FLAG bindFlag{};
if (buffer_view_target == ARRAY_BUFFER)
    bindFlag = D3D11_BIND_VERTEX_BUFFER;
else if (buffer_view_target == ELEMENT_ARRAY_BUFFER)
    bindFlag = D3D11_BIND_INDEX_BUFFER;
```

그런데 buffer_view_target 이 명시되지 않는 경우도 있다.
1. Skin 의 inverseBindMatrices 데이터인 경우
2. animation_sampler 의 input 과 output 데이터인 경우

전자의 경우는 D3D11_BIND_CONSTANT_BUFFER 로 대응하여 constant buffer 를 생성한다.
후자의 경우는 ID3D11Buffer 를 생성하는 것이 아니라 데이터를 float 타입으로 reinterpret 하여 사용한다.
