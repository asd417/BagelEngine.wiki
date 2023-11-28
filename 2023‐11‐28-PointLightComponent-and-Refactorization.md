Removing old code related to gameobject and simple rendering system made it clear to me how can ``PointLightComponent`` fit inside the current ECS design. 

To render transparent sprites, the old system creates a map for sorted light. 
```
for (auto& kv : frameInfo.gameObjects) {
    auto& obj = kv.second;
    if (obj.pointLight == nullptr) continue;
    auto offset = frameInfo.camera.getPosition() - obj.transform.translation[0];
    float disSquared = glm::dot(offset, offset);
    sortedlights[disSquared] = obj.getId();
}

for (auto it = sortedlights.rbegin(); it != sortedlights.rend();++it) 
{
 //Send push constant and execute draw command
}
```

With the new ECS, the entt library allows sorting of transform component using lambda function
```
frameInfo.registry.sort<TransformComponent>([&](const auto& lhs, const auto& rhs) {
    glm::vec3 lhsOffset = camPos - lhs.translation[0];
    float lhsDisSquared = glm::dot(lhsOffset, lhsOffset);
    glm::vec3 rhsOffset = camPos - rhs.translation[0];
    float rhsDisSquared = glm::dot(rhsOffset, rhsOffset);

    //Need to sort it so that close things are last
    return lhsDisSquared > rhsDisSquared;
});

auto view = frameInfo.registry.view<TransformComponent, PointLightComponent>();
view.use<TransformComponent>();
for (auto [entity, transformComp, pointLightComp] : view.each())
{
 //Send push constant and execute draw command
}
```

Also to allow mixing of components, I've decided to separate out the pointlight-related data into ``PointLightComponent``.
Although this makes sense in ECS structure, the previous structure used x value of scale for radius, which can possibly cause undesired effect later.
```
struct PointLightComponent {
    glm::vec4 color = { 1.0f,1.0f,1.0f,1.0f }; //4th is strength
    float radius = 1.0f;
};
```

This is how the current implementation looks like.

![pointlightcomp](https://github.com/asd417/BagelEngine/assets/33945246/723e313e-6cb6-4ce8-ae6f-dbdae87beed5)

Also made small change to the ``TextureComponentBuilder::buildComponent()`` to save memory when trying to repeatedly allocate same texture resource.

```
std::string filenameStr(filePath);
if (lastBoundTextureName == filenameStr)
{
	//Don't bind again. Just use the last bound texturehandle
	targetComponent->textureHandle = descriptorManager.getLastTextureHandle();
	lastBoundTextureName = filenameStr;
	std::cout << filenameStr << " same as the last bound texture. Skipping memory allocation\n";
	return;
}
lastBoundTextureName = filenameStr;
```
It's a simple code that can easily save a lot of resource particularly when binding textures for grass as an example.
This will be implemented for the model vertex buffer.
