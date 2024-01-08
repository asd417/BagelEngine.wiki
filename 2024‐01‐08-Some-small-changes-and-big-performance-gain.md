When I implemented bindless descriptor set structure, I only used one descriptorset to make sure that I dont make it more complex. But while looking through this [vulkan "bible"](https://github.com/SaschaWillems/Vulkan) I noticed that they are updating the code to not use ``vkDeviceQueueWaitIdle`` command at the end to improve performance. I looked through the code and it looks like using ``vkQueueWaitIdle`` along with ``vkQueuePresentKHR``is the better way to do. I haven't yet read through all the code so I'm not sure how easy it is to implement this for my engine but I did notice that ``VkPresentInfoKHR`` takes in imageindex, which is "the Index of the swapchain image to queue for presentation" This reminded me that I broke the 1 to 1 matching of swapchain and descriptor set and reimplemented the descriptorset-per-swapchain system. This was simple as all I needed to do was feeding in the ``FrameInfo`` struct with the indexed descriptorset and making sure that the ``storeStuff functions`` in ``BGLBindlessDescriptorManager`` runs on a loop for all descriptorsets in the ``std::array<VkDescriptorSet, BGLSwapChain::MAX_FRAMES_IN_FLIGHT> bindlessDescriptorSet``

As a result this brought about 170 to 200% performance gain compared to using just single descriptorset for all swapchains. Frame rate increased from 1000 on average to between 2700 and 3000.

Using ``vkQueueWaitIdle`` instead of ``vkDeviceWaitIdle`` turned out to be slower. 
![device_wait_idle](https://github.com/asd417/BagelEngine/assets/33945246/a399e431-dfa8-4da1-a9b2-2e94da345f8d)

This is with ``vkDeviceWaitIdle``

![device_wait_idle2](https://github.com/asd417/BagelEngine/assets/33945246/e9e32cd0-dc67-4beb-8ff7-2a638f5a4fe0)

This is with ``vkQueueWaitIdle``, showing that it is 50% performance decrease.

My guess is that although ``vkDeviceWaitIdle`` is a heavier operation by design, it is faster when the queue is so small and simple like my current engine. I plan on keeping this changable by #define inside ``bagel_engine_swap_chain.hpp`` so that when the engine becomes larger I use the proper syncronization.

