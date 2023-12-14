While having a ``TransformComponent`` that stores translation as array brings a lot of benefit, it has one major problem: It is very memory inefficient. When I fixed the component to use ``std::array`` instead of ``std::vector`` (the way I should have done in the first place), I realized how having large array really is ineffient. I should have known but seeing the huge size (36024 byte when MAX_TRANSFORM_PER_ENT = 1000) made it very clear. And in most games, there will be more times when entities only need 1 transform information and therefore no need for instanced rendering or buffer storage for storing transform data. So I turned it into ``TransformArrayComponent`` and made a new simple ``TransformComponent`` that only holds 1 transform data. 

For now, I will only implement PhysicsSystem to be compatible with ``TransformComponent`` only rather than trying to make it work for ``TransformArrayComponent`` as well. It should remove a lot of headaches.

These are the physics components 
```
	struct PhysicsComponent {
		glm::vec3 position;
		glm::vec3 velocity;
		glm::vec3 force;
		float mass;
		uint8_t colliderTypeFlag;
	};

	struct SphereColliderComponent {
		std::array<glm::vec3, COLLIDER_PER_ENT> center;
		std::array<float, COLLIDER_PER_ENT> radius;
	};

	struct PlaneColliderComponent {
		std::array<glm::vec3, COLLIDER_PER_ENT> normal;
		std::array<float, COLLIDER_PER_ENT> distance;
	};

	struct CapsuleColliderComponent {
		std::array<glm::vec3, COLLIDER_PER_ENT> center1;
		std::array<glm::vec3, COLLIDER_PER_ENT> center2;
		std::array<glm::vec3, COLLIDER_PER_ENT> c1c2;
		std::array<float, COLLIDER_PER_ENT> radius;
	};

```
The ``PhysicsSystem`` loops over all entities with ``PhysicsComponent`` and reads which colliders it is using from ``uint8_t colliderTypeFlag``. It will then look up the ColliderComponent which holds ``COLLIDER_PER_ENT`` count of collidershapes inside. Each entity can hold ``COLLIDER_PER_ENT`` number of each type as most entities will need more than 1 collidershape. For example a humanoid ragdoll would need 2 capsule collider per arm and leg, 3 for torso and 1 for head minimum.

Unlike other physics systems that use collision table of function pointers, I'm using a more straightforward method: a wall of if statements.

```
auto group = registry.group<PhysicsComponent>();
for (auto entityA : group)
{
	for (auto entityB : group)
	{
		if (entityA == entityB) continue;

		auto& physCompA = group.get<PhysicsComponent>(entityA);
		auto& physCompB = group.get<PhysicsComponent>(entityB);

		bool IsSphereA =	physCompA.colliderTypeFlag && ColliderFlag::SPHERE;
		bool IsSphereB =	physCompB.colliderTypeFlag && ColliderFlag::SPHERE;
		bool IsPlaneA =		physCompA.colliderTypeFlag && ColliderFlag::PLANE;
		bool IsPlaneB =		physCompB.colliderTypeFlag && ColliderFlag::PLANE;
		bool IsCapsuleA =	physCompA.colliderTypeFlag && ColliderFlag::CAPSULE;
		bool IsCapsuleB =	physCompB.colliderTypeFlag && ColliderFlag::CAPSULE;

		if (IsSphereA && IsSphereB) {
			auto& sphereA = registry.get<SphereColliderComponent>(entityA);
			auto& sphereB = registry.get<SphereColliderComponent>(entityB);
		}
		if (IsSphereA && IsPlaneB) {
			auto& sphereA = registry.get<SphereColliderComponent>(entityA);
			auto& planeB = registry.get<PlaneColliderComponent>(entityB);
		}
		if (IsSphereA && IsCapsuleB) {
			auto& sphereA =	registry.get<SphereColliderComponent>(entityA);
			auto& capsuleB = registry.get<CapsuleColliderComponent>(entityB);
		}
		if (IsPlaneA && IsPlaneB) {
			auto& planeA = registry.get<PlaneColliderComponent>(entityA);
			auto& planeB = registry.get<PlaneColliderComponent>(entityB);
		}
		if (IsPlaneA && IsCapsuleB) {
			auto& planeA = registry.get<PlaneColliderComponent>(entityA);
			auto& capsuleB = registry.get<CapsuleColliderComponent>(entityB);
		}
		if (IsCapsuleA && IsCapsuleB) {
			auto& capsuleA = registry.get<CapsuleColliderComponent>(entityA);
			auto& capsuleB = registry.get<CapsuleColliderComponent>(entityB);
		}
	}
}
```
This means that I dont need to check or swap around pointers to fit collision test parameter functions because looping entire entity list with double for-loop guarantees checking for all possible permutation of entityA and entityB. For this to work calculated velcity needs to be stored in the component as part of ``aggregateFrameVelocity`` which every collsion test will increment or decrement.
