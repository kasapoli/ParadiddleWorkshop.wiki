* **Your Mod directory and .pak file should have the same name:** If you would like to name your Mod, "MyFantasticMod" it should be located in Paradiddle/Mods/MyFantasticMod and the content of the mod should be in a .pak file named MyFantasticMod.pak (Paradiddle/Mods/MyFantasticMod/MyFantasticMod.pak).

* **All your mod content should be located in the same directory and a data label should be used to tag this content for packaging:** This is to ensure that all the mod content gets packaged in the same .pak file. If you are familiar with .pak system and packaging you can go for an alternative approach **but following this guide is strongly recommended.** We utilize Data Asset Labels to tag assets to get packaged together. You can find one of these labels already created for you in Game/MyMod/MyModDataAssetLabel. Feel free to rename this and use it or create your own in your mod directory. Please note that this asset label should be located right under your main mod directory. Placing it to any other subdirectories will cause issues. Some adjustment will have to be made after the creation of the label.

![Img Dataassetlabel](../Images/img_dataassetlabel.png)

**1-Chunk ID:** The id to be used to tag assets that are going to be packaged together. You can use any positive integer other than 0 (Used for anything that is untagged) and 10 (used for the example mod)

**2-Cook Rule:**  Unreal Engine's automatic cook conditions can complicate your process. It is better and safer to use "Always cook"option.

**3-Label Assets in Directory:** Should be set to true as to get all assets under the directory labelled properly.

**4-Include Redirectors:**  It is better to avoid/clean up redirectors but they should be included if they exist.
If all these settings are done properly, your mod assets will get packaged in the same .pak file and will be available in the project directory once you package it. For example if you package you mod for Windows, you will find the .pak file of your mod in ProjectDirectory/ParadiddleWorkshop/Saved/StagedBuilds/Windows/ParadiddleWorkshop/Content/Paks/pakchunk<Chunk_ID>-Windows.pak. You can then rename this .pak file to comply with the naming convention given above.

* **There should be a Mod Manager Actor class in your main mod directory that complies with the naming convention:** We utilize a ModManagerActor (/Script/ModContent.ModManagerActor) class to allow hooking mod content to the main app. This class will be sought after by the main app once your mod gets loaded and an instance of this class will be created. The main app will then call an initialization function within this class to allow you to initialize your mod functionality. For all this to happen, a child class of this ModManagerActor class should be created in your main mod driectory (Game/MyMod) and it should be named (YourModName)ManagerActor, (i.e. for a mod named "MyWonderfulMod" this class should be named "MyWonderfulModManagerActor").

![Img Modmanager](../Images/img_modmanager.png)

* **Do not modify common classes:** Do not modify any of the classes provided in Game/Workshop. These do not get packaged with your mod content and any modifications will get lost and cause issues if they are referenced.

* **Do not modify render settings:** The shaders compiled for your mod should be usable by the main app. Many render settings affect shaders generated for Unreal Engine materials, thus changing them is likely to cause incompatibilites. We recommend not changing recnder settings unless you are certain that no compatibility issues will arise. 