# FBX 애니메이션

### 1. Structure
```c++
	struct OutMeshData
	{
		bool is_skinned = false;

		string mesh_name;
		string material_name;
		vector<Vertex> vertices;
		vector<SkinnedVertex> skinned_vertices;
		vector<UINT>   indices;
		vector<IndexWeight> index_weight;
		map<UINT, XMMATRIX> bind_poses;
	};

	struct OutAnimData
	{
		map<UINT, vector<XMMATRIX>> animations;
		UINT start_frame = 0;
		UINT end_frame = 0;
	};
```

FBX 갓 뽑아낸 메쉬와 애니메이션의 정제되지 않은 데이터는 이렇게 생겼습니다. 여기서 모델의 애니메이션을  
재생하는 데 필요한 것은 다음 두 가지 변수입니다.
```c++
map<UINT, XMMATRIX> bind_poses;
map<UINT, vector<XMMATRIX>> animations;
```
바인드 포즈는 기본 포즈가 적용된 스켈레톤이며 UINT가 그 인덱스입니다.  
애니메이션은 각 인덱스의 포즈마다 곱해줘야 할 애니메이션 행렬 트랙입니다.  
매 프레임마다 모든 인덱스의 바인드 포즈에 애니메이션 행렬을 하나씩 곱해줌으로서 스켈레톤 애니메이션이 재생됩니다.  

### 1. Process
```c++
void RenderSystem::PlayAnimation(Skeleton& skeleton, Animation& animation)
{
	map<UINT, XMMATRIX>* res_skeleton = RESOURCE->UseResource<map<UINT, XMMATRIX>>(skeleton.skeleton_id);
	vector<OutAnimData>* res_animation = RESOURCE->UseResource<vector<OutAnimData>>(animation.anim_id);

	static float keyframe = res_animation->begin()->start_frame;

	if (keyframe >= res_animation->begin()->end_frame)
		keyframe = res_animation->begin()->start_frame;

	for (auto bp : *res_skeleton)
	{
		XMMATRIX anim_matrix = bp.second * res_animation->begin()->animations.find(bp.first)->second[keyframe];
		cb_skeleton.data.mat_skeleton[bp.first] = XMMatrixTranspose(anim_matrix);
	}

	keyframe += 60.f / TM_FPS;

	device_context->UpdateSubresource(cb_skeleton.buffer.Get(), 0, nullptr, &cb_skeleton.data, 0, 0);
	device_context->VSSetConstantBuffers(2, 1, cb_skeleton.buffer.GetAddressOf());
}
```
**현재 애니메이션 = 바인드 포즈 * 애니메이션 벡터[현재 프레임]**  
모든 바인드 포즈마다 이 작업을 수행하며 상수 버퍼에는 역행렬로 넘겨줍니다.  
이후 정점 쉐이더에서 정점 정보에 포함된 Index, Weight 값으로 상수 버퍼로 들어온 애니메이션 행렬과 월드 행렬이   
곱해지면서 애니메이션이 재생됩니다.