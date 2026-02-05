We have done our best to remove as many limitations as possible to offer our mod developers a wide range of creative freedom. However, some limitations persist both due to the structure of the engine and our implementation of the modding infrastructure. Below is a list of known limitations:

* **Material Creation Limitations for Binary Version of Unreal Engine:** (Does not apply for the source version) Mod developers who opt for the binary version of Unreal Engine 5.4 will have to create materials by creating Material Instances of the materials we have provided in the project. These materials can be found in Content/Workshop/Materials. Multiple parent materials have been created to answer for different needs. (e.g. M_OpaqueLit is a suitable parent material for any material that would interact with light and would not require transparency.)

![Img Material Library](Images/img_MaterialLibrary.png)

* **Adding Content through C++:** Due to the structure Unreal Engine's .pak mounting system we utilize for modding, adding C++ code to mods is not possible. Any functionality shoud be implemented through Blueprints.

 
* **Mods with Same Names:** Mods and searched and loaded based on their names. Thus, mods with the same name will create conflicts and may cause neither to work propperly. Using a mod name that is likely to be unique is strongly recommended.