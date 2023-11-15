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
for (auto i = 0u; i < 2u; ++i) {
	const auto entity = registry.create();
	registry.emplace<bagel::TransformComponent>(entity, 2.0f*i, 2.0f * i, 2.0f * i);
	registry.emplace<bagel::ModelDescriptionComponent>(entity, bglDevice);
	registry.emplace<bagel::TextureComponent>(entity, bglDevice);
}
auto view = registry.view<ModelDescriptionComponent, TextureComponent>();
for (auto [entity, modelDescComp, textureComponent] : view.each()) {
	auto& mdc = view.get<ModelDescriptionComponent>(entity);
	auto& tc = view.get<TextureComponent>(entity);
	auto modelBuilder = new ModelDescriptionComponentBuilder(bglDevice, mdc);
	modelBuilder->buildComponent("../models/rocketlauncher.obj");
	delete modelBuilder;

	auto textureBuilder = new TextureComponentBuilder(bglDevice, tc, *globalPool, *modelSetLayout);
	textureBuilder->loadImageAsTexture("../materials/models/c_rocketlauncher.ktx");
	delete textureBuilder;
}
```