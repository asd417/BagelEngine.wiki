I came to realize that after implementing ``BGLModelBufferManager``, ``ModelDescriptionComponent`` became a pointer to the data inside the buffer manager, meaning that having it as a component only adds cache misses and there is no benefit as a component.

To fix this, I am removing ``BGLModelBufferManager``and make the components hold its own VkBuffer and VkDeviceMemory handle. 

While it made more sense to have a unified manager for textures due to bindless descriptor model and how I dont need to loop over the textures as often, this is not the case for the models that need to be looped through every frame.