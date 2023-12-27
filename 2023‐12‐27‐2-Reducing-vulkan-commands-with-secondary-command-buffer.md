I'm thinking about how I can reduce the number of command buffer recording so that it is only done when it is necessary. But from my understanding it seems like rerecording is necessary if I want to send any new push constant data or update imgui ui or even update data in the storage buffer. So the only time when rerecording is not necessary is when everything is either static or when every change in scene is calculated in shader using data from storage buffer. Keeping track of commandbuffer-invalidating change should be easy enough as a single bool variable in the BGLDevice class which is now a singleton class, making it simple to access from anywhere in the engine.

For example, although I havent yet implemented this fully, all Set~() calls in TransformComponent or TransformArrayComponent can change the commandbuffer recording variable. Since TransformComponent is being used for the camera and all other transforms in the engine (so far) any entity movement should be captured by this. This means that Jolt needs to stop updating if all entities with physics components are 'sleeping' or if all entities are static. There should be a callback for this but I need to check that from the documentation.

I think if there are updates required by the IMGUI part, I should be able to keep track of that using callbacks but not sure how yet.

After some research I realized that I can use secondary command buffers to record commands to, meaning I can significantly reduce the number of commands recorded while also have individual parts like imgui update independently. 

Vulkan lets me record commands to secondary command buffer and "execute that as part of the primary command buffer" using ``vkCmdExecuteCommands(3)`` 
For this, I can have a imgui commands recorded to the primary command buffer and if there is are changes detected by the ``BGLDevice::getRecordCMD()``(which is a simple function that returns true if there are any changes in any of the ``TransformComponent`` or ``TransformArrayComponent``) I can recording another command buffer, and run ``vkCmdExecuteCommands(3)`` to draw 3d scene.

To give the taste of how it feels like to not re-record command buffer every frame:
![notrecording](https://github.com/asd417/BagelEngine/assets/33945246/d3d49a85-61ef-45bf-a0c0-4b3ae7145cb7)
I'm getting a minimum of 8000 fps with max fps nearing 12500. Between 400~600% speed increase compared to re-recording command buffer every frame