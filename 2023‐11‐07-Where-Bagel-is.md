At the moment Bagel is in its very basic state:
It has two rendering systems:
* Simple Render System
  * Supports UV-mapped texture
  * Supports Specular Reflection (No way to control specularity for now)
  * Supports creating lights using Uniform Buffer
* Point Light System
  * Renders a 2d billboard sprite at the positions of the lights to simulate light glows

![texture2](https://github.com/asd417/BagelEngine/assets/33945246/6da44a35-18c8-4c95-a2b0-b67e6e4fcd0d)

Bagel is based on [this vulkan engine series]( https://www.youtube.com/watch?v=Y9U9IE0gVHA&list=PL8327DO66nu9qYVKLDmdLW_84-yE4auCR&ab_channel=BrendanGalea ) but the channel seems to have stopped releasing tutorials after Alpha Blending and Transparency tutorial. I have then implemented texture loading using this [repo](https://github.com/KhronosGroup/Vulkan-Samples/blob/main/samples/api/texture_loading/texture_loading.cpp). This is where I learned about the ktx texture format.
The Engine itself can support `MAX_IMAGE_COUNT` number of textures to be passed into `VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER` descriptor

Right now I can load ktx textures using `BGLTexture` class.
All images are passed through as an array of images and each vertices access textures for models through index, passed in vertex push data

I need to come up with an abstraction that brings together the textures and models in one place.
Along with that I need to be able to dynamically reassign images in descriptors with the images.

Currently image loading happens before the render loop
```
		//Load in the two images I want to use for the scene
		std::unique_ptr<BGLTexture> texture1 = createTextureImage("../textures/texture.ktx");
		std::unique_ptr<BGLTexture> texture2 = createTextureImage("../textures/c_rocketlauncher.ktx");

		VkDescriptorImageInfo imageInfo1 = texture1->getDescriptorImageInfo();
		VkDescriptorImageInfo imageInfo2 = texture2->getDescriptorImageInfo();
		std::array<VkDescriptorImageInfo, 2> imageInfos = { imageInfo1, imageInfo2 };

		std::vector<VkDescriptorSet> globalDescriptorSets(BGLSwapChain::MAX_FRAMES_IN_FLIGHT);
		for (int i = 0; i < globalDescriptorSets.size(); i++) {
			std::cout << "Looping descriptor sets. Index: " << i << "\n";
			
			VkDescriptorBufferInfo bufferInfo = uboBuffers[i]->descriptorInfo();
			BGLDescriptorWriter(*globalSetLayout, *globalPool)
				.writeBuffer(0, &bufferInfo)
				.writeImages(1, imageInfos.data(), imageInfos.size())
				.build(globalDescriptorSets[i]);
```

I think I can use ``vkUpdateDescriptorSets`` which can take in ``VkCopyDescriptorSet`` to perform copying descriptor set but I'm not sure how expensive this command. I should probably only call this whenever there is a need to change the images I'm sending

I should also be mindful that I eventually want to implement ECS. It should be intuitive since I can link up one component to one rendering system. For example, a 'light component' would add the entity's location data to the ```GlobalUBO```

Another feature I want is Binary Space Partitioning since I'm familiar with the concept as I have extensive experience with level creation for Valve games such as Team Fortress 2 and Portal 2. This however implies that a scene would need its own compile step to calculate visibilities like what ``vvis.exe`` does.

From a quick read on wikipedia, BSP aims to solve vertex sorting problem that arises when using `painter's algorithm.` But Vulkan is capable of rendering objects in correct order(except ones with transparency in some edge cases). So rather than using it to draw, I want to use that as a optimization techique so I can calculate what is visible rapidly and then fill in `GlobalUBO` accordingly.

I can already see some possible edge cases and rendering bugs that can happen with this method however: If a light is outside the potentially visible leaf, and is shining the light on an object that is visible, the object will stop receiving that light when it should. A workaround would be to travel one more layer of the tree and only load in lights from those. 

I was adviced that when swapping out textures I should create allocate multiple descriptorsets and swap them out by binding different ones based on need with ``vkCmdBindDescriptorSets`` Also learned that rendering a single game object is done by loading in one model, bind descriptorsets for that model, render and repeat. Each model has submeshes with different materials and each submeshes have one descriptorSet. ``vkAllocateDescriptorSets`` saves the allocated descriptorSet and each model should therefore hold vector of these.


Advice I got from a member in Vulkan Game Engine Dev discord: 
```
for anything that can change from frame to frame you MUST have separate descriptor sets for each frame, as well as separate buffers (e.g global ubo) and textures
for anything that doesn't changes every frame like static textures you only need 1 such descriptor and 1 such texture
about descriptor pool - unless you are on mobile you can set it's numbers to some huge values and be happy with this
why? because ever huge descriptor pools aren't used unless needed
on some vendor (nvidia specifically) descriptor pool is basically no-op wrapper, because their gpu don't care if your pool is exhaused, it still won't give you an error 
on mobile - descriptor pool chain will work i guess
```

In order to implement this, I should first split the setlayout into globalset and modelset. Currently the globalSetLayout includes 2 VkDescriptorSetLayoutBinding: UBO at index 0 and image descriptor at index 1. I want to bind and allocate model-specific descriptorset on model load and bind that with vkCmdBindDescriptorSets with firstSet set to 1. This also means that I need to fix the constructor of each rendering system to take in the two descriptorSetLayouts so that I can set [VkPipelineLayoutCreateInfo](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkPipelineLayoutCreateInfo.html)::setLayoutCount to match

For now the point_light_render_system will not need these changes as it only needs UBO to know where to draw the light glow effect


When implementing the above problem I ran into a problem where only the GlobalUBO descriptorset for frame buffer 0 is being bound. Turns out ``vkAllocateDescriptorSets`` failed because I was binding more descriptor set in the pool but the ``maxSets`` was set to only 2 for double buffering with single descriptor set.
