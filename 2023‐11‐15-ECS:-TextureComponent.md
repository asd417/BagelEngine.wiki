``TextureComponent`` stores all necessary data required to render a texture. This include sampler, image layout, imageView, extent and so on.

```
struct TextureComponent {
	VkSampler      sampler;
	VkImage        image;
	VkImageLayout  image_layout;
	VkDeviceMemory device_memory;
	VkImageView    view;
	uint32_t       width, height;
	uint32_t       mip_levels;
	VkDescriptorSet descriptorSet;

	BGLDevice& bglDevice;
	TextureComponent(BGLDevice& device);
	~TextureComponent();
	VkDescriptorImageInfo getDescriptorImageInfo() const { return { sampler , view , image_layout }; }
};
```

This component is built by ``TextureComponentBuilder`` defined as follows

```
class TextureComponentBuilder
{
public:
	TextureComponentBuilder(
		BGLDevice& _bglDevice, 
		TextureComponent& _targetComponent, 
		BGLDescriptorPool& _globalPool,
		BGLDescriptorSetLayout& _modelSetLayout);
	~TextureComponentBuilder();
	void loadImageAsTexture(const char* filePath, VkFormat imageFormat = VK_FORMAT_R8G8B8A8_SRGB);
private:
	void loadKTXImageInStagingBuffer(const char* filePath, VkFormat format);
	void generateImageCreateInfo(VkFormat imageFormat);
	void generateSubresRange();
	void setImageLayoutTransfer(VkImage image);
	void setImageLayoutShaderRead();
	void generateSamplerCreateInfo();
	void generateImageViewCreateInfo(VkFormat imageFormat, VkImage image);
	uint32_t width;
	uint32_t height;
	uint32_t mipLvl;
	std::vector<ktx_size_t> imageBufferOffset{};
	
	ktx_size_t   ktxTextureSize;

	VkImageSubresourceRange subresRange{};
	std::vector<VkBufferImageCopy> buffCpyRegions{};
	VkImageCreateInfo imageCreateInfo{};
	VkImageMemoryBarrier imageMemBarrier{};
	VkSamplerCreateInfo samplerCreateInfo{};
	VkImageViewCreateInfo imageViewCreateInfo{};

	std::unique_ptr<BGLBuffer> stagingBuffer;
	BGLDevice& bglDevice;
	BGLDescriptorPool& globalPool;
	TextureComponent& targetComponent;
	BGLDescriptorSetLayout& modelSetLayout;
};
```

Example of creating entity with model and texture:
```
void FirstApp::loadECSObjects() {
	auto modelBuilder = new ModelDescriptionComponentBuilder(bglDevice);
	auto textureBuilder = new TextureComponentBuilder(bglDevice, *globalPool, *modelSetLayout);
	for (auto i = 1u; i < 3u; ++i) {
		const auto entity = registry.create();
		auto& tfc = registry.emplace<bagel::TransformComponent>(entity, 2.0f*i, 2.0f * i, 2.0f * i);
		
		for (auto ii = 1u; ii < 3000u; ++ii) {
			tfc.addTransform({ 2.0f * i, 2.0f * i - 1.0f * ii, 2.0f * i });
		}

		auto& mdc = registry.emplace<bagel::ModelDescriptionComponent>(entity, bglDevice);
		auto& tc = registry.emplace<bagel::TextureComponent>(entity, bglDevice);

		modelBuilder->setBuildTarget(&mdc);
		modelBuilder->buildComponent("../models/rocketlauncher.obj");

		textureBuilder->setBuildTarget(&tc);
		textureBuilder->buildComponent("../materials/models/c_rocketlauncher.ktx");
	}
	delete modelBuilder;
	delete textureBuilder;
```

Here are some benchmarks:

Rendering 6 rocket launchers from Team Fortress 2:

![Rendering 6 rocket launchers from tf2](https://github.com/asd417/BagelEngine/assets/33945246/ea96393f-c90f-4f19-b545-0f9866d18276)

Rendering 60 rocket launchers from Team Fortress 2:

![Rendering 60 rocket launchers from tf2](https://github.com/asd417/BagelEngine/assets/33945246/37016ed2-ed88-46f5-9f02-cccd998dfd61)

Rendering 600 rocket launchers from Team Fortress 2:

![Rendering 600 rocket launchers from tf2](https://github.com/asd417/BagelEngine/assets/33945246/077701c7-08a7-4a59-a37b-b457bb491484)

Rendering 6000 rocket launchers from Team Fortress 2:

![Rendering 6000 rocket launchers from tf2](https://github.com/asd417/BagelEngine/assets/33945246/2b818917-e38c-4f79-af65-bf9ded78c548)

Pretty straight forward benchmark result because there is no opmization trick implemented at all. There is no lod system or mipmap. But thanks to storing transform information in vector, I can save up plenty of memory. 

Trying to create 11 separate ``ModelDescriptionComponent``s caused crash due to failure to allocate vertex buffer. This should be easy to fix since at the moment the model loading does not load index buffer meaning that loading each model is about 8 times more expensive, since the model has clean topology so that each vertex is part of 4 quads or 8 triangles. Also there seems to be a bug causing bigger buffer allocation then required since each creation of single ModelDescriptionComponent is causing device to allocate increasing amount of memory.

It didnt take long to find the source of this bug.
It was the issue with ```ModelDescriptionComponent``` since it is adding all the previously loaded verex data to the next model-loading

![vertexcount](https://github.com/asd417/BagelEngine/assets/33945246/79d833c5-6dd5-41d0-a07a-51e882307915)

It crashs when I try to create 20 ``ModelDescriptionComponent`` because the poolsize is that small
```
#define MAX_MODEL_COUNT 10
	FirstApp::FirstApp()
	{
		
		globalPool = BGLDescriptorPool::Builder(bglDevice)
			.setMaxSets(BGLSwapChain::MAX_FRAMES_IN_FLIGHT + MAX_MODEL_COUNT)
			.addPoolSize(VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER, BGLSwapChain::MAX_FRAMES_IN_FLIGHT + MAX_MODEL_COUNT)
			.addPoolSize(VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER, BGLSwapChain::MAX_FRAMES_IN_FLIGHT + MAX_MODEL_COUNT)
			.build();
```