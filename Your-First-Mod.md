You can follow this section to create the basic infrastructure of your first mod. Please make sure that you have properly completed [Installation](Installation) and you have a good understanding of [Rules and Guidelines](Rules-and-Guidelines) and [Limitations](Limitations) before proceeding.

For this section, we will be creating a mod named "MyWonderfulMod". You can replace this name with your desired mod name but make sure to adjust the names of files and classes accordingly.

Please note that instead of creating a mod from scratch, you can rename the MyMod directory and the files within it to create your mod. If you do so, please make sure to comply with the naming conventions mentioned in the [Rules and Guidelines](Rules-and-Guidelines).
### The Manager Actor:
Lets start off by creating he compulsory manager actor mentioned in the [Rules](Rules), that  handles the main functionality of your mod. It has class functions that get called by the main application when certain events occur. In the child class you will create, override these functions to handle the occurance of the pertaining event. You can find more information about these function in /Script/ModContent.ModManagerActor. 

By right clicking on the content browser in your mod directory (Game/MyWonderfulMod) you can create a new Blueprint Class . In the class selection menu, search for ModManagerActor and select is as the parent class. Name this class MyWonderfulModManagerActor.

In the blueprint editor of the MyWonderfulModManagerActor, override the InitModFromMain function. This function gets called by the main app once your mod gets loaded and an instance of this class is created. You can use this function to initialize your mod functionality. For example, you can print a message to the screen to make sure that your mod is working properly.

### The Data Asset Label:

Next, we will be creating a data asset label to tag the content of our mod for packaging. By right clicking on the content browser in your mod directory (Game/MyWonderfulMod) you can create a new Miscellaneous/Data Asset. In the class selection menu, search for Primary Asset Label and select it as the parent class. Name this asset MyWonderfulModDataAssetLabel. (There is actually no rule that makes this name compulsory but choosing a name that is easy to identify is always recommended).


In the details panel of this asset, set the following settings:
* **Chunk ID:** The id to be used to tag assets that are going to be packaged together. You can use any positive integer other than 0 (Used for anything that is untagged), 10 (used for the example mod), 11 (Used for MyMod if you are not using it already) and 12 (Used for DemoMod).
* **Cook Rule:** It is better and safer to use "Always cook"option.
* **Label Assets in Directory:** Should be set to true as to get all assets under the directory labelled properly.

### Packaging and Testing the Mod:

You can actually package your mod at this stage and use it! You can test functionality by spawning a simple actor in the InitModFromMain function of your manager actor. 

Use shipping configuration for packaging and package your project. Once the packaging process is complete, navigate to ProjectDirectory/ParadiddleWorkshop/Saved/StagedBuilds/Windows(or Android)/ParadiddleWorkshop/Content/Paks and find the .pak file that has the same chunk id with the one you have set for your data asset label. 

Rename this .pak file to MyWonderfulMod.pak and move it to Documents/Paradiddle/Mods/MyWonderfulMod directory for Windows and sdcard/Paradiddle/Mods/MyWonderfulMod for Android. 

Now, your mod should appear in the Paradiddle's menu!

