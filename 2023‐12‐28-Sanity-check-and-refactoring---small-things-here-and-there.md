Is it really necessary to reduce the number of command buffer recordings? The performance gain at the moment is high because the blocking factor is the cpu but when the scene becomes large enough, the blocking factor will be the gpu so reducing cpu time isn't as important. Game logic will run on separate thread too and most importantly, there wont be a lot of cases where nothing on the screen changes. I'm not making a wallpaper engine so something is bound to change.

There are some relatively small things I've been wanting to implement. First is a ``TransformHierachyComponent`` which applies parent-child relation between different transform components so that the child components follow its parent component. For this, ``TransformComponent`` now has to have local tranform data. Also, applying transform of a child component has to happen after applying physics and hierachy transform to the parent component.

To calculate this efficiently, a ``TransformHierachyComponent`` holds a ``depths`` value, which is a value that will indicate how deep the component is in the "hierachy tree". In reality, there is no real tree structure and instead this depths will be used to sort the components so that components with lower value of depth will have their transform updated before a ``TransformHierachyComponent`` with higher depths value gets updated.

This is the hierachy system implemented.
![hierachytest](https://github.com/asd417/BagelEngine/assets/33945246/dfda46f5-7191-4779-bc41-78ad0f99e0ea)

It does not work with Jolt physics yet but the plan is to add kinematic interface to allow parented object to have physics collision