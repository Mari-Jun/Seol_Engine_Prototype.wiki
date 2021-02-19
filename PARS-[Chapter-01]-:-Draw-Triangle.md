# Draw Traingle

DircetX12를 이용하여 삼각형을 출력하기 위한 과정을 알아보겠다.

***
### 정점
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
### Shader에 관해서
이렇게 정점을 가진 삼각형을 그리는 법을 살펴보았다.   
하지만 이것을 그리기 위한 Shader를 정의하지 않았다.   
```
struct VS_IN
{
	float3 position : POSITION;
	float4 color : COLOR;
};
셰이더에 입력되는 정점들의 특성

void ColorShader::CreateShader()
{
	m_VSBlob = CompileShader(L"Color.hlsl", "VSMain", "vs_5_1");
	m_PSBlob = CompileShader(L"Color.hlsl", "PSMain", "ps_5_1");
}
//셰이더의 생성

void ColorShader::CreateInputLayout()
{
	m_InputLayouts.emplace_back(D3D12_INPUT_ELEMENT_DESC{ "POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, 0, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 });
	m_InputLayouts.emplace_back(D3D12_INPUT_ELEMENT_DESC{ "COLOR", 0, DXGI_FORMAT_R32G32B32A32_FLOAT, 0, 12, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 });
}
정점들의 특성에 부합하는 Input Layout.

```
여기서 중요한 점은 Input Layout의 수가 정점들의 특성의 수보다 적으면 안된다는 것이다.   
즉 더 많은 정보를 넘겨주는 것은 상관 없지만 적은 정보를 넘겨주면 오류가 발생하게 된다.

***
### Root Signature에 관해서   
Root Signature는 렌더링 파이프라인에 묶여야 하는 자원들이 무엇이고, 어떻게 입력 레지스터들에 대응 되는지를 정의한다.   
예를 들면 Constant Buffer (카메라 뷰, World Transform)등 
하지만 단순히 삼각형만 그리는 지금은 Constant Buffer를 사용하지 않기 때문에 기본적인 Root Signature를 작성하였다.
```
bool RenderFactory::CreateRootSignatures()
{
	ID3D12RootSignature* defaultRootSignature = nullptr;

	D3D12_ROOT_SIGNATURE_DESC rsDesc;
	rsDesc.NumParameters = 0;
	rsDesc.pParameters = nullptr;
	rsDesc.NumStaticSamplers = 0;
	rsDesc.pStaticSamplers = nullptr;
	rsDesc.Flags = D3D12_ROOT_SIGNATURE_FLAG_ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT;

	ID3DBlob* signatureBlob = nullptr;
	ID3DBlob* errorBlob = nullptr;
	HRESULT result = D3D12SerializeRootSignature(&rsDesc, D3D_ROOT_SIGNATURE_VERSION_1, &signatureBlob, &errorBlob);
		
	if (errorBlob != nullptr)
	{
		OutputDebugStringA((char*)errorBlob->GetBufferPointer());
	}
	if (FAILED(result)) return false;

	auto device = m_DirectX12->GetDevice();
	device->CreateRootSignature(0, signatureBlob->GetBufferPointer(), signatureBlob->GetBufferSize(), IID_PPV_ARGS(&defaultRootSignature));
	m_RootSignatures.insert({ "Default", defaultRootSignature });

	if (signatureBlob != nullptr)
	{
		signatureBlob->Release();
	}
	if (errorBlob != nullptr)
	{
		errorBlob->Release();
	}

	return true;
}
```
이렇듯 각 Shader에 호환되는 Root Signature를 생성하여 그리기 호출 전에 CommandList에 알려주어야 한다.
```
void RenderFactory::Draw()
{
	auto commandList = m_DirectX12->GetCommandList();
	commandList->SetGraphicsRootSignature(m_RootSignatures["Default"]);

	m_Shaders[ShaderType::Color]->Draw();
	m_RenderCompFactory->Draw(ShaderType::Color);
}

```

***
### Pipeline State에 관해서
객체들을 사용하기 위해 Pipeline state object가 필요하다.

```
bool ColorShader::CreatePSO(ID3D12RootSignature* rootSignature)
{
	D3D12_GRAPHICS_PIPELINE_STATE_DESC psoDesc;
	ZeroMemory(&psoDesc, sizeof(psoDesc));
	psoDesc.InputLayout = { m_InputLayouts.data(), (UINT)m_InputLayouts.size() };
	psoDesc.pRootSignature = rootSignature;
	psoDesc.VS = { reinterpret_cast<BYTE*>(m_VSBlob->GetBufferPointer()), m_VSBlob->GetBufferSize() };
	psoDesc.PS = { reinterpret_cast<BYTE*>(m_PSBlob->GetBufferPointer()), m_PSBlob->GetBufferSize() };
	psoDesc.RasterizerState = CreateRasterizerState();
	psoDesc.BlendState = CreateBlendState();
	psoDesc.DepthStencilState = CreateDepthStencilState();
	psoDesc.SampleMask = UINT_MAX;
	psoDesc.PrimitiveTopologyType = D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE;
	psoDesc.NumRenderTargets = 1;
	psoDesc.RTVFormats[0] = DXGI_FORMAT_R8G8B8A8_UNORM;
	psoDesc.SampleDesc.Count = m_DirectX12->IsMass4xEnable() ? 4 : 1;
	psoDesc.SampleDesc.Quality = m_DirectX12->IsMass4xEnable() ? m_DirectX12->GetMsaa4xQuality() - 1 : 0;
	psoDesc.DSVFormat = DXGI_FORMAT_D24_UNORM_S8_UINT;

	HRESULT result = m_DirectX12->GetDevice()->CreateGraphicsPipelineState(&psoDesc, IID_PPV_ARGS(&m_PipelineState));
	if (FAILED(result)) return false;

	return true;
}
```
앞서 정의했던 InputLayout과 VSBlob, PSBlob, 이 셰이더와 호환되는 Root Signature를 지정한다.   
그리고 PSO를 생성하면 된다.   
이렇게 생성된 PSO역시 물체들을 그리기 전에 
```
void Shader::Draw()
{
	auto commandList = m_DirectX12->GetCommandList();
	commandList->SetPipelineState(m_PipelineState);
}
```
이렇게 설정해주면 된다.

정리하자면 단순히 삼각형을 그리는데 있어서 삼각형의 정점의 정보를 담을 수 있는 Vertex Buffer가 필요하고 그 Buffer를 렌더링 파이프라인에 묶기 위한 Verter Buffer View가 필요하다.  
또한 Root Signature는 사용할 셰이더와 호환이 되어야 하고 PSO를 사용해서 Shader의 정보에 맞게 작성한 후 각각 Draw를 하기 전에 CommandList에 설정해 주어야 한다.