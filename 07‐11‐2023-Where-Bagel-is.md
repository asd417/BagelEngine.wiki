At the moment Bagel is in its very basic state:
It has two rendering systems:
* Simple Render System
  * Supports UV-mapped texture
  * Supports Specular Reflection (No way to control specularity for now)
  * Supports creating lights using Uniform Buffer
* Point Light System
  * Renders a 2d billboard sprite at the positions of the lights to simulate light glows

The Engine itself can support `MAX_IMAGE_COUNT` number of textures to be passed into `VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER` descriptor

Right now I can load ktx textures using `BGLTexture` class.
All images are passed through as an array of images and each vertices access textures for models through index, passed in vertex push data
