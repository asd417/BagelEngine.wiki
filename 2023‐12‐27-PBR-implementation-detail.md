Since an entity can only have 1 component per type, I defined some child structs that wraps the ``TextureComponent``

```
struct DiffuseTextureComponent : TextureComponent {};
struct EmissionTextureComponent : TextureComponent {};
struct NormalTextureComponent : TextureComponent {};
struct RoughnessMetalTextureComponent : TextureComponent {};
```

Every rendered model has ``ModelDescriptionComponent`` for me this indicates that the component has to know which texture components will be used for the rendering. ``ModelDescriptionComponent.textureMapFlag`` hold a composition of these bit flags
```
enum TextureCompositeFlag {
	DIFFUSE =    0b0000'0001,
	EMISSION =   0b0000'0010,
	NORMAL =     0b0000'0100,
	ROUGHMETAL=  0b0000'1000
};
```
The ``ModelRenderSystem`` reads this flag and reads the appropriate components.

```
if (modelDescComp.textureMapFlag & ModelDescriptionComponent::TextureCompositeFlag::DIFFUSE)	push.diffuseTextureHandle =	frameInfo.registry.get<DiffuseTextureComponent>(entity).textureHandle;
if (modelDescComp.textureMapFlag & ModelDescriptionComponent::TextureCompositeFlag::EMISSION)	push.emissionTextureHandle =	frameInfo.registry.get<EmissionTextureComponent>(entity).textureHandle;
if (modelDescComp.textureMapFlag & ModelDescriptionComponent::TextureCompositeFlag::NORMAL)	push.normalTextureHandle =	frameInfo.registry.get<NormalTextureComponent>(entity).textureHandle;
if (modelDescComp.textureMapFlag & ModelDescriptionComponent::TextureCompositeFlag::ROUGHMETAL)	push.roughmetalTextureHandle =	frameInfo.registry.get<RoughnessMetalTextureComponent>(entity).textureHandle;
```
The roughmetaltexture stores data on both the roughness and the metallic values in its R and G value respectively. Although this system requires updating the flag whenever a new texture component is added to entity, I think this structure allows for good scability when the type of texture required increases in the future.

Currently I'm also working on wireframe renderpipeline for adding some debug-rendering.