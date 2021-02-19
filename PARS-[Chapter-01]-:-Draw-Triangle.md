# Draw Traingle

DircetX12를 이용하여 삼각형을 출력하기 위한 과정을 알아보겠다.

***

삼각형은 3개의 정점으로 이루어져있다. 이 3개의 정점을 GPU가 그려주어야 하는데 GPU가 정점들에 접근하기 위해서는 Buffer라는 GPU 자원에 넣어야 한다.   
보통 정적 기하구조를 그릴 때는 정점 버퍼들을 기본 힙에 저장한다. 하지만 기본 힙에 있는 정점들을 CPU가 수정하지 못한다. 그래서 필요한 것이 Upload Buffer이다.   
이제 정점버퍼를 만들었으면 렌더링 파이프라인에 묶어야 한다. 이를 위해 정점 버퍼 뷰(D3D12_VERTEX_BUFFER_VIEW)가 필요하다.   
그 후에는 렌더링 파이프라인의 한 입력 슬롯에 묶어주면 된다.  
마지막으로 Upload Buffer는 복사가 완료 된 후에 해제해주면 된다.   
이를 위한 코드들을 살펴보겠다. (참고로 여기서는 Index Buffer를 사용하지 않았다. 추후에 추가하겠지만 배워가는 입장에서는 Vertex Buffer만 사용하는 것이 더 좋다고 생각했기 떄문이다.)   
```
void DiffuseMesh::SetVertex(const std::vector<DiffuseVertex>& vertex)
{
	m_DiffuseVertex = vertex;

	m_VertexCount = vertex.size();
	m_Stride = sizeof(DiffuseVertex);
}
우리가 사용할 Vertex의 정보를 입력받는다.

void DiffuseMesh::SetBuffer(ID3D12Device* device, ID3D12GraphicsCommandList* commandList)
{
	m_VertexBuffer = D3DUtil::CreateBufferResource(device, commandList, m_DiffuseVertex.data(), m_Stride * m_VertexCount,
		D3D12_HEAP_TYPE_DEFAULT, D3D12_RESOURCE_STATE_VERTEX_AND_CONSTANT_BUFFER, &m_VertexUploadBuffer);

	m_VertexBufferView.BufferLocation = m_VertexBuffer->GetGPUVirtualAddress();
	m_VertexBufferView.StrideInBytes = m_Stride;
	m_VertexBufferView.SizeInBytes = m_VertexCount * m_Stride;
}
Vertex Buffer를 생성하고 Vertex Buffer View를 생성한다.

void Mesh::Draw(ID3D12GraphicsCommandList* commandList)
{
	commandList->IASetPrimitiveTopology(m_PrimitiveTopology);
	commandList->IASetVertexBuffers(m_Slot, 1, &m_VertexBufferView);
	commandList->DrawInstanced(m_VertexCount, 1, m_Offset, 0);
}
그 후 그려준다.

```

***
이렇게 정점을 가진 삼각형을 그리는 법을 살펴보았다.   
하지만 이것을 그리기 위한 Shader를 정의하지 않았다.   
우리가 이번 그리기에 사용할 셰이더는 [Color.hlsl](https://github.com/Mari-Jun/Physics_and_Rendering_Simulation/blob/master/PARS/src/PARS/Renderer/Shader/HLSL/Color.hlsl)이다.
