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

Currently I'm also working on wireframe renderpipeline for adding some debug-rendering. I'm also thinking about how I can reduce the number of command buffer recording so that it is only done when it is necessary. But from my understanding it seems like rerecording is necessary if I want to send any new push constant data or update imgui ui or even update data in the storage buffer. So the only time when rerecording is not necessary is when everything is either static or when every change in scene is calculated in shader using data from storage buffer. Keeping track of commandbuffer-invalidating change should be easy enough as a single bool variable in the ``BGLDevice`` class which is now a singleton class, making it simple to access from anywhere in the engine.

For example, although I havent yet implemented this fully, all ``Set~()`` calls in ``TransformComponent`` or ``TransformArrayComponent`` can change the commandbuffer recording variable. Since ``TransformComponent`` is being used for the camera and all other transforms in the engine (so far) any entity movement should be captured by this. This means that Jolt needs to stop updating if all entities with physics components are 'sleeping' or if all entities are static. There should be a callback for this but I need to check that from the documentation.

I think if there are updates required by the ``IMGUI`` part, I should be able to keep track of that using callbacks but not sure how yet.