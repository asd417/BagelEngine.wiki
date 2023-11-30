Before tackling indirect rendering or trying any other optimization, I decided that it would be best to implement index array loading first. The system to render indexed model is there but the ``ModelDescriptionComponentBuilder::loadModel()`` was not actually filling in the ``indices`` vector. So I wrote a quick implementation using ``std::map``

```
std::map<BGLModel::Vertex, int> vertexMap{};
int vertInt = 0;
for (const auto& shape : shapes) {
  for (const auto& index : shape.mesh.indices) {
    BGLModel::Vertex vertex{};
    if (index.vertex_index >= 0) {
			vertex.position = { attrib.vertices[3 * index.vertex_index + 0] , attrib.vertices[3 * index.vertex_index + 1] , attrib.vertices[3 * index.vertex_index + 2] };
		}
		vertex.color = { attrib.colors[3 * index.vertex_index] , attrib.colors[3 * index.vertex_index + 1] , attrib.colors[3 * index.vertex_index + 2] };

    if (index.normal_index >= 0) {
			vertex.normal = { attrib.normals[3 * index.normal_index + 0] , attrib.normals[3 * index.normal_index + 1] , attrib.normals[3 * index.normal_index + 2] };
		}
    if (index.texcoord_index >= 0) {
			vertex.uv = { attrib.texcoords[2 * index.texcoord_index + 0] , 1 - attrib.texcoords[2 * index.texcoord_index + 1] };
		}
    int index;
    if (auto search = vertexMap.find(vertex); search != vertexMap.end()) {
      //vertex already exists in map
      index = search->second;
    } else {
      //new vertex
      vertexMap.emplace(vertex, vertInt);
      index = vertInt;
      vertInt++;
      vertices.push_back(vertex);
    }
      //vertices.push_back(vertex);
      indices.push_back(index);
  }
}
```

It's a small modification to the example code from tinyobjloader library to create vertex map, and retrieve vertex index if it encounters an existing vertex.

This is the result:

![wrongindexbuffer](https://github.com/asd417/BagelEngine/assets/33945246/8335aed2-fd95-4e79-99dc-7ef8a8c8eb29)

It's completely broken! So I decided to test with another model:

![wrongindexbuffer2](https://github.com/asd417/BagelEngine/assets/33945246/b97175e8-7c81-44c0-aa1c-ed8e7d960871)

But this icosphere renders completely fine so the algorithm of using map to create index array must be correct. Then I had an idea that maybe the smoothing of vertices is causing this issue? So I tested with a sphere with vertex smoothing applied.

![wrongindexbuffer3](https://github.com/asd417/BagelEngine/assets/33945246/a5c5d4a2-5f3b-483c-aa7f-026d4274647a)

It looks fine...

![wrongindexbuffer4](https://github.com/asd417/BagelEngine/assets/33945246/483d2383-4207-4cea-ac72-4a1c05fef253)

But the inside is full of needless faces. This implies that there is a problem with how duplicate vertices are detected.

In order to make ``std::map`` using ``BGLModel::Vertex`` I had to implement some operators.

```
struct Vertex {
	glm::vec3 position;
	glm::vec3 color;
	glm::vec3 normal;
	glm::vec2 uv;
	uint32_t texture_index;

	static std::vector<VkVertexInputBindingDescription> getBindingDescriptions();
	static std::vector<VkVertexInputAttributeDescription> getAttributeDescriptions();

	bool Vertex::operator=(const Vertex& other) const {
		return std::tie(
			position.x,position.y,position.z, 
			color.x,color.y,color.z,
			normal.x,normal.y,normal.z) 
			== std::tie(other.position.x, other.position.y, other.position.z,
				other.color.x, other.color.y, other.color.z,
				other.normal.x, other.normal.y, other.normal.z);
	}
	bool Vertex::operator<(const Vertex& other) const {
		return std::tie(
			position.x, position.y, position.z,
			color.x, color.y, color.z,
			normal.x, normal.y, normal.z)
			< std::tie(other.position.x, other.position.y, other.position.z,
				other.color.x, other.color.y, other.color.z,
				other.normal.x, other.normal.y, other.normal.z);
	}
	bool Vertex::operator>(const Vertex& other) const {
		return std::tie(
			position.x, position.y, position.z,
			color.x, color.y, color.z,
			normal.x, normal.y, normal.z)
			> std::tie(other.position.x, other.position.y, other.position.z,
				other.color.x, other.color.y, other.color.z,
				other.normal.x, other.normal.y, other.normal.z);
	}
};
```
I've removed the color comparison from the above code and tested again.

![wrongindexbuffer5](https://github.com/asd417/BagelEngine/assets/33945246/2ffdb37a-dd29-4086-860b-43f85964977f)

However the issue seems to persist. So I made a new model to test the difference of using smooth faces and flat faces. But I noticed something else.
![extraface0](https://github.com/asd417/BagelEngine/assets/33945246/46b956c4-c0ad-43db-97c9-939e86746a53)

![extraface](https://github.com/asd417/BagelEngine/assets/33945246/44a21fe5-fbc5-4991-92a1-8a04f28e505d)

There is an extra face rendered.

To figure out what is going on I installed renderdoc and went through drawcalls
![renderdoc1](https://github.com/asd417/BagelEngine/assets/33945246/e5174893-cd69-4165-8985-bf74c09d929d)
![renderdoc2](https://github.com/asd417/BagelEngine/assets/33945246/1e29a281-fdb6-4568-96cb-1ca5c106e852)
and it shows that the draw indexed call is properly rendering but there is another drawcall afterwards that draws the additional face.

![renderdoc3](https://github.com/asd417/BagelEngine/assets/33945246/e6f56f7b-574b-4e23-95f6-6944db58c8e9)
As it turns out I was simply missing an else in an if statement...

Because it was trying to draw the same model but only using vertex array with many of its duplicate vertices removed, it was drawing triangles that should not be possible.

After fixing that I heard that indirect drawing is slow and only good for modifying draw data on gpu such as culling. I'll have to look into it.
