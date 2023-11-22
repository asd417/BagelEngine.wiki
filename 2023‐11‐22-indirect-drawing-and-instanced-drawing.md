Bindless Design is now fully implemented and ``TextureComponentBuilder`` is refactorized into ``TextureComponentBuilder`` and ``BGLBindlessDescriptorManager`` which will now manage all ubo, storage buffer, and imageview and holds the single descriptorset.

My next goal is to implement indirect drawing and instanced drawing. This 
[stackoverflow](https://stackoverflow.com/questions/54619507/whats-the-correct-way-to-implement-instanced-rendering-in-vulkan) page outlines how instanced drawing works.

To do indirect drawing, I first need to merge all vertices into one vertex buffer and while doing so fill in drawindirectcommand buffer that will be fed into drawindirect command.

One possible way of optimizing this could be by combining all static vertices from single visleaf into one buffer that will be stored and unchanged throughout. Combining all visible vertices every frame could be performance intensive so I imagine this is faster.

I also need to investigate how I'll implement point light rendering with the entity component system. 
Transparent objects need to be rendered from back to front.
According to this [answer](https://github.com/skypjack/entt/discussions/832) I can create a PriorityComponent and feed it into view so that I access the data at specific order. 