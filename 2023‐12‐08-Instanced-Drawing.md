There's been less time to work on this engine but I'm implementing one feature at a time.

Using the array of transforms inside ``TransformComponent``, the ``ModelRenderSystem`` now performs instanced rendering. 
To store this data, the ``ModelRenderSystem`` keeps a ``BGLBuffer`` that is initialized in its constructor and stores in the descriptorManager.

```
ModelRenderSystem::ModelRenderSystem(BGLDevice& device, VkRenderPass renderPass, std::vector<VkDescriptorSetLayout> setLayouts, std::unique_ptr<BGLBindlessDescriptorManager> const& _descriptorManager) : bglDevice{ device }, descriptorManager{ _descriptorManager }
{
	objDataBuffer = std::make_unique<BGLBuffer>(
		bglDevice,
		sizeof(OBJDataBufferUnit),
		10000,
		VK_BUFFER_USAGE_STORAGE_BUFFER_BIT,
		VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT);
	objDataBuffer->map();
	descriptorManager->storeBuffer(objDataBuffer->descriptorInfo());
```

Then when drawing each rendering it first loops through the transform array to create ``OBJDataBufferUnit`` which is stored at the ``ModelRenderSystem.objDataBuffer`` with the appropriate offset.

```
if (modelDescComp.hasIndexBuffer) {
	vkCmdBindIndexBuffer(frameInfo.commandBuffer, modelDescComp.indexBuffer, 0, VK_INDEX_TYPE_UINT32);
	for (int i = 0; i < transformComp.translation.size(); i++) {

                ...

		OBJDataBufferUnit objData{};
		objData.modelMatrix = transformComp.mat4(i);
		objData.normalMatrix = transformComp.normalMatrix(i);
                
		objDataBuffer->writeToBuffer(&objData, sizeof(objData), i * sizeof(OBJDataBufferUnit));
	}
	objDataBuffer->flush();
	vkCmdDrawIndexed(frameInfo.commandBuffer, modelDescComp.indexCount, transformComp.translation.size(), 0, 0, 0);
```
This is 10001 instances of an axis model to demonstrate.

![instanced](https://github.com/asd417/BagelEngine/assets/33945246/6d261ece-98a9-4703-b4f8-2b4e2422aa43)

![instanced2](https://github.com/asd417/BagelEngine/assets/33945246/ba391217-e828-4091-afbb-3177de1e91d5)

After fixing the code to only bind PushConstant once per drawcall and reducing its size to only include texturehandle, we see 500% performance boost

![instanced3](https://github.com/asd417/BagelEngine/assets/33945246/80457cc7-34a1-4caa-9979-1d7827b81632)

