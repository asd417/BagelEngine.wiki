With school starting, I was not able to put as much time into updating this as I wished to.

But I was able to rework the model loading process.

The purpose of this rework was to reduce the size of the pushconstant. Instead of sending material descripor index through pushconstant, I am now embedding the index into vertex attribute. This allows models to have as many materials as it needs and reduces the size of pushconstant significantly but comes at a cost of reworking the model loading process and losing the flexibility of dynamically setting material to a model by switching out texture component.

Now the new process of loading model starts with loading texture first, creating a material set which is a vector of ``Material`` struct, and configuring the material set to the model loader before loading the model.

```
auto& dc = registry.emplace<DiffuseTextureComponent>(entity);
auto& nc = registry.emplace<NormalTextureComponent>(entity);
auto& rc = registry.emplace<RoughnessMetalTextureComponent>(entity);
textureBuilder->setBuildTarget(&dc);
textureBuilder->buildComponent("/materials/Bricks089_1K-PNG_Color.png");
textureBuilder->setBuildTarget(&nc);
textureBuilder->buildComponent("/materials/Bricks089_1K-PNG_NormalGL.png");
textureBuilder->setBuildTarget(&rc);
textureBuilder->buildComponent("/materials/Bricks089_1K-PNG_Roughness.png");

Material material{};
material.name = "New Material";
material.albedoMap = dc.textureHandle[0];
material.normalMap = nc.textureHandle[0];
material.roughMap = rc.textureHandle[0];

std::vector<Material> materials = { material };
		
modelBuilder->saveNormalData();
modelBuilder->configureModelMaterialSet(&materials);
ModelComponent& model = modelBuilder->buildComponent<ModelComponent>(entity, "/models/cylinder.obj", ComponentBuildMode::FACES);
```

With this new structure, it doesn't make much sense to have a texture component at all. The point of it was to allow setting material to a model of same entity with just the component but when the material info is `baked` into the vertices, it is not as easy to switch it out. 

There is a way to set the material index in succession, specifying the material offset from the 0th index, sending this info to pushconstant, and adding material offset to the material relative index.

For example, if a model has 3 materials, it can set the material index to 0,1,2 while loading the model.
The descriptor can then load 3 needed texture in succession so that the indices of the textures are consecutive. (desecriptor index 54, 55, 56 for example)
then the material offset would be 54.
The vertex shader can then add material offset to material index (resulting in 54+0, 54+1, 54+2)
This model can change its material to a different set by changing the material offset (can change the textures to ones at index 72,73,74 for example by setting the material offset to 72)

Of coure this design then creates a problem that I have to keep the descriptor in tact.
What if I unload textures in the middle of the descriptor? Loading 3 textures after that could put the textures at non-consecutive order. (for example, removing texture at index 10 while next available index is at 30 would load 3 textures into 10, 30, 31 which is not consecutive.)

this is when I have to start considering flexibility vs performance.