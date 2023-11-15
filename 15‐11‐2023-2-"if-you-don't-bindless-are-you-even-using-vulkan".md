That's what I was told when I asked a question about what the maximum descriptorset pool size should be in a discord server.

It seems to refer to this: [Bindless Descriptor](https://dev.to/gasim/implementing-bindless-design-in-vulkan-34no) and I should do more digging into this later.

At the same time, I am looking to implement GPU-driven rendering. This refers to technique of drawing using vkCmdDrawIndexed() which is a drawcall that takes in buffer as parameter. According to this [link](https://vkguide.dev/docs/gpudriven/gpu_driven_engines/) it taking buffer as input means it is possible to preprocess data with compute shader.