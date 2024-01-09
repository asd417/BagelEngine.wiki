Today I implemented some features I've been wanting to implement for a while. 

First is quaternion ``GetLookVector()`` function. I couldnt figure out why ``glm::quatLookAt()`` wasn't giving the accurate result especially with its poor documentation. I eventually read somewhere that Opengl uses -z as forward so the input vector had to be flipped and then the z of its output quaternion had to be flipped. Also includes a fix for when the look direction is parallel to the up vector.

Second is the infopanels. It uses ``InfoComponent`` and ``TransformComponent`` to render and position an invisible imgui window at screenspace. This will be more useful in the future as a debugging tool.

Third is the grid. It's rendered by ``WireframeRenderSystem`` which uses ``VK_POLYGON_MODE_LINE`` and ``VK_PRIMITIVE_TOPOLOGY_LINE_LIST`` to draw lines. The grid itself is generated and the spherical shape is an application of the ``WireframeRenderSystem`` paired with ``BGLJolt``

![update1](https://github.com/asd417/BagelEngine/assets/33945246/3f754b51-5634-45af-a6cf-4f349edd2267)
The stretched out axis model uses the new ``GetLookVector()`` function to always be rotated towards the small axis model.

![update2](https://github.com/asd417/BagelEngine/assets/33945246/f16715b1-361e-4300-9d72-6b5803d862b7)
This picture shows the collision model rendering in action. ``CollisionModelComponent`` holds its own ``glm::vec3 collisionScale`` member to scale the collision model by the size of the collision model rather than the size of the visible model. For this, ``TranformComponent`` now has ``glm::mat4 mat4Scaled(glm::vec3)`` function to calculate the transform matrix using the specified scale.

There are number of under-the-hood changes but most important one is the change with ``ModelDescriptionComponentBuilder``. While implementing ``WireframeComponent`` I originally created a ``WireframeComponentBuilder`` class. But I quickly realized that at this rate I would have to make separate builder class for all model-related components in the future. So the builder class is reworked into ``ModelComponentBuilder`` which does not need a ``targetComponent`` and only takes in references of `modelName`, `vertexCount`, and `indexCount`, making it available to any type of component.

Lastly, I've removed BGLModel as it is no longer relevant.