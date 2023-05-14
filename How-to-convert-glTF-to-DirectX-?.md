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
## How to handle Buffer View?
[glTF 2.0 specs](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#buffers-and-buffer-views-overview) 에 따라서  
> buffer views with vertex indices and attributes would be copied to the appropriate GPU buffers
buffer view 를 ID3D11Buffer 로 변환하면 된다.  
buffer view 는 target 이라는 정보를 가지고 있다. 그리고 이를 D3D11_BIND_FLAG 에 대응시킬 수 있다.
```c++
D3D11_BIND_FLAG bindFlag{};
if (buffer_view_target == ARRAY_BUFFER)
    bindFlag = D3D11_BIND_VERTEX_BUFFER;
else if (buffer_view_target == ELEMENT_ARRAY_BUFFER)
    bindFlag = D3D11_BIND_INDEX_BUFFER;
```

target 이 명시되지 않는 경우도 있다.
1. Skin 의 inverseBindMatrices 데이터인 경우
2. animation_sampler 의 input 과 output 데이터인 경우

전자의 경우는 constant buffer 혹은 structured buffer 를 생성한다.
후자의 경우는 ID3D11Buffer 를 생성하는 것이 아니라 데이터를 float 타입으로 재해석하여 사용한다.

## How to handle Accessor?
- type and componentType
accessor.type 과 accessor.componentType 조합을 스위치나 조건문을 통해 `DXGI_FORMAT` 으로 변환한다.  
그리고 `ID3D11DeviceContext::IASetIndexBuffer(...)` 함수의 인자로 사용하거나 `D3D11_INPUT_ELEMENT_DESC::Format` 에 할당한다.

- byteOffset
accessor 가 mesh.primitive.attributes 로부터 참조될 때, bufferView.byteStride 와 조합하여 사용한다.
accessor.byteOffset 은 bufferView.byteStride 를 초과할 수 있다.  
따라서 accessor.byteOffset 을 D3D11_INPUT_ELEMENT_DESC::AlignedByteOffset 에 바로 대입하면 오류가 발생한다.  
왜냐하면 accessor.byteOffset = baseByteOffset + alignedByteOffset 이기 때문이다.

예를 들어, 어떤 mesh 가 primitive 2개를 가지고 있다고 가정하자. 각각 prim_A, prim_B 라고 부르겠다.  
vertex 가 { POSITION, NORMAL } 의 형태이고, prim_A, prim_B 각각 vertex 를 10개씩 가지고 있다고 가정하자.
그리고 buffer view 가 prim_A 와 prim_B 의 attribute 데이터를 연속적으로 저장하고 있다고 가정하자.

bufferView.byteStride = 24, bufferView.byteLength = 480 이다.
이 때 prim_B 의 attributes 중  
"POSITION" 이 가리키는 accessor 는 accessor.byteOffset = 240
"NORMAL" 이 가리키는 accessor 는 accessor.byteOffset = 252

이러한 형태가 된다.

d3d11 에서는 이를 2가지 형태로 해석할 수 있다.
1. `ID3D11DeviceContext::IASetVertexBuffers()` 함수 호출 시 매개변수 pOffsets 의 인자로 { 0, 240 } 을 전달한다.
2. `ID3D11DeviceContext::Draw()` 함수 호출 시 매개변수 BaseVertexLocation의 인자로 (240 / 24) 를 전달한다.

즉 startByteOffset 을 어떻게 해석할 것이냐의 문제이다.  
첫 번째 방식은 baseByteOffset 을 그대로 byteOffset 으로 해석한다.  
`ID3D11DeviceContext::IASetVertexBuffers()` 함수를 각 mesh.primitive 를 랜더링할 때마다 호출해야 한다는 문제점이 있다.  
그래도 거의 모든 에셋을 이 방식으로 문제없이 처리할 수 있다.

두 번째 방식은 baseByteOffset 을 BaseVertexLocation으로 해석하여 아래와 같은 계산을 한 것이다.  
BaseVertexLocation = accessor.byteOffset / bufferView.stride  
AlignedByteOffset = accessor.byteOffset % bufferView.stride  
그러나 이 방식은 버퍼 구조가 특이한 모델을 제대로 처리하지 못 한다.  
예를 들어, [Buggy](https://github.com/KhronosGroup/glTF-Sample-Models/tree/master/2.0/Buggy)
