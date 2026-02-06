* **Using ModData Data Asset as a container for you mod functionality:**  We have created a Data Asset to help modders keep references to essential assets well organized. You can observe the usage of this in the example mod provided in the project. It is especially recommended for mods that have a large variety of content and functionality.


* **Using Lights:** If your mod includes new environments, it is required to use some light sources to illuminate Paradiddle assets that use lighting such as drums. Keep in mind however, each light introduces a performance cost which may cause issues especially on mobile platforms. Thus, it is recommended for mod developers to consider this as a potential bottleneck.

* **Collisions and Colliders:** Any mod that includes interactable assets and/or custom drums will require the use of colliders. Unreal Engine creates complex and simple colliders for every mesh automatically. Using the complex collider of a mesh is not recommended especially for drum meshes where soundness of collision are essential. Opting either for the simple collider or creating a collider component and ignoring mesh collision is recommended. 

* **Textures:** Mod developers should keep an eye on the sizes of texture files used in their mods. Very large textures might induce prolonged load times.