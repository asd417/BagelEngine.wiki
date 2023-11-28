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
