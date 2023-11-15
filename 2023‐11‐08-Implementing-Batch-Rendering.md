Implementing Separate descriptor set for model only was successful. Now loading model allocates its own descriptor set and those individual descriptor sets are bound right before the model is drawn.

This gives me an idea how to do batch rendering: Have a single model instance include multiple pushconstants and bind individually before sending draw command. This means that there is no reason to bind different descriptor sets for each drawn model.

This is the function that draws each model
```
void SimpleRenderSystem::renderGameObjects(FrameInfo& frameInfo)
{
	bglPipeline->bind(frameInfo.commandBuffer);
	//uint32_t ints[1] = {static_cast<uint32_t>(sizeof(frameInfo.globalDescriptorSets[1])) };
	vkCmdBindDescriptorSets(
		frameInfo.commandBuffer,
		VK_PIPELINE_BIND_POINT_GRAPHICS,
		pipelineLayout,
		0, //first set
		1, //descriptorSet Count 
		&frameInfo.globalDescriptorSets,
		0, nullptr);
	
	for (auto& kv : frameInfo.gameObjects) {
		auto& obj = kv.second;
		if (obj.model == nullptr) continue;
		SimplePushConstantData push{};
		push.modelMatrix = obj.transform.mat4();
		push.normalMatrix = obj.transform.normalMatrix();

		auto objTextureDescriptor = obj.model->getTextureDescriptorSet();
		std::array<VkDescriptorSet, 1> descriptors = { objTextureDescriptor };
		vkCmdBindDescriptorSets(
			frameInfo.commandBuffer,
			VK_PIPELINE_BIND_POINT_GRAPHICS,
			pipelineLayout,
			1, //first set
			descriptors.size(), //descriptorSet Count 
			descriptors.data(),
			0, nullptr);

		vkCmdPushConstants(
			frameInfo.commandBuffer,
			pipelineLayout,
			VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT,
			0,
			sizeof(SimplePushConstantData),
			&push);
		obj.model->bind(frameInfo.commandBuffer);
		obj.model->draw(frameInfo.commandBuffer);
	}
}
```
``obj.model->bind(frameInfo.commandBuffer);`` binds the vertex buffer and index buffer. This means that for batch rendering this section can be skipped.
Basically a model class can hold multiple transform and the simple_render_system will loop over them to create multiple push constants to draw model while only binding descriptorSet, vertex buffer, and index buffer only once.

BGLModel now has:
```
std::vector<TransformComponent> transforms{};
```
and the function above now looks like this:
```
void SimpleRenderSystem::renderGameObjects(FrameInfo& frameInfo)
{
	bglPipeline->bind(frameInfo.commandBuffer);
	//uint32_t ints[1] = {static_cast<uint32_t>(sizeof(frameInfo.globalDescriptorSets[1])) };
	vkCmdBindDescriptorSets(
		frameInfo.commandBuffer,
		VK_PIPELINE_BIND_POINT_GRAPHICS,
		pipelineLayout,
		0, //first set
		1, //descriptorSet Count 
		&frameInfo.globalDescriptorSets,
		0, nullptr);
	
	for (auto& kv : frameInfo.gameObjects) {
		auto& obj = kv.second;
		if (obj.model == nullptr) continue;

		auto objTextureDescriptor = obj.model->getTextureDescriptorSet();
		std::array<VkDescriptorSet, 1> descriptors = { objTextureDescriptor };
		obj.model->bind(frameInfo.commandBuffer);
		vkCmdBindDescriptorSets(
			frameInfo.commandBuffer,
			VK_PIPELINE_BIND_POINT_GRAPHICS,
			pipelineLayout,
			1, //first set
			descriptors.size(), //descriptorSet Count 
			descriptors.data(),
			0, nullptr);
		for (int i = 0; i < obj.transforms.size(); i++) {
			SimplePushConstantData push{};
			push.modelMatrix = obj.transforms[i].mat4();
			push.normalMatrix = obj.transforms[i].normalMatrix();
			vkCmdPushConstants(
				frameInfo.commandBuffer,
				pipelineLayout,
				VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT,
				0,
				sizeof(SimplePushConstantData),
				&push);
			obj.model->draw(frameInfo.commandBuffer);
		}
	}
}
```

However since camera uses ``viewerObject`` to control its movement, BGLGameObject classes needs ``createDefaultTransform()`` to initialize its default position which initializes a default ``TransformComponent`` and appends to ``transforms``.

For now we'll use the viewerObjects's transform at 0 index to control camera. 
```
camera.setViewYXZ(viewerObject.transforms[0].translation, viewerObject.transforms[0].rotation);
```
Later, I should be able to swap the position of the camera to other indices.

This one change managed to break so many things across the engine. Most of them will get temporary fix of using index 0 

Result:
![batchrendering](https://github.com/asd417/BagelEngine/assets/33945246/27363b05-44bb-44af-8ca2-add76c1b7ce1)


While it is obvious that this is more performant than binding multiple descriptor sets, vertex buffer, and index buffer that all has same info, I should preferably do a proper benchmark to compare the exact difference. Might do that once there are significantly more features implemented.

Now that's implemented, I'm looking into more advanced lighting using an [OpenGL Guide](https://learnopengl.com/Advanced-Lighting/Gamma-Correction) and prepare to move rendering into PBR
