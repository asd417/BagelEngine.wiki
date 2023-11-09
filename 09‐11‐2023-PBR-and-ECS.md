Yesterday I studied the theories behind PBR shading. But I am also getting some idea on how to handle batch rendering using entity component system.
In this system, model rendering would be split into two categories:
* Generic Render System
  * The Model Description Struct would hold all the data required to render a single model: Transform matrix, the descriptor set, the vertex buffer, and the index buffer. This means looping over models would be easier since the memories will be placed close together.
* Batch Render System
  * This system will hold all the data required to render a single mode, and the system will use the transform matrix to render at different places. If the entities also have animation data struct, then the system can read and transform the vertex buffer per iteration of the entities. This means the batch rendering will allow each instances to have different animations. (although in that case the vertex buffer will have to be rebound. Still faster as the binding of descriptorset is skipped)
  * It's important to note that this 'batch' rendering is not 'batch' in a sense that all rendering is done in a single drawcall as it would still require multiple calls of ``vkCmdDraw`` It just means that binding of the required data only happens once.


