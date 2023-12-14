While having a ``TransformComponent`` that stores translation as array brings a lot of benefit, it has one major problem: It is very memory inefficient. When I fixed the component to use ``std::array`` instead of ``std::vector`` (the way I should have done in the first place), I realized how having large array really is ineffient. I should have known but seeing the huge size (36024 byte when MAX_TRANSFORM_PER_ENT = 1000) made it very clear. And in most games, there will be more times when entities only need 1 transform information and therefore no need for instanced rendering or buffer storage for storing transform data. So I turned it into ``TransformArrayComponent`` and made a new simple ``TransformComponent`` that only holds 1 transform data. 

For now, I will only implement PhysicsSystem to be compatible with ``TransformComponent`` only rather than trying to make it work for ``TransformArrayComponent`` as well. It should remove a lot of headaches.


