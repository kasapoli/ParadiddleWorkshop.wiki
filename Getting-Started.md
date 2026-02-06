### Project Structure
This project was created using Unreal Engine 5.4. You'll need to install Unreal Engine with the matching version to open it and create mods that are comptaible with Paradiddle. Please note that even if the project loads without issues on a different version of Unreal Engine, any created mods might have compatibility issues with the main app. 
The project includes:
* An example mod that features simple versions of the application cases mentioned in the description. (Game/TestMod)
* Another example mod, developement of which has been recorded and published on our Youtube channel. (Game/DemoMod)
* An empty mod directory that can be renamed to serve as your mod. (Game/MyMod)
* Assets that are necessary to create mods and some mod features, classes to inherit from. (Game/Workshop)

### Mod File and Directory Structure
Unreal Engine uses .pak files to store and load assets at runtime. Thus, any mod content is expected to be stored in a .pak file. We currently do not support multiple .pak files for one mod, therefore any mod created for Paradiddle should comprise of a single .pak file. 

Any asset or class that is referenced in your mod should be packaged in the .pak file of your mod for it to run without issues. One exception to this, are the assets given in the Game/Workshop directory. These are common assets with the main application and don't need to be packaged along with your mod content. **If you are not experienced in creating and manipulating .pak files, we strongly recommend following the practices mentioned in [Rules for Mod Development](Rules).**

The main application will search for mods at startup. The parent directory of mod content is the same with that of custom songs and drum layouts. For example, as custom songs are located under Documents/Paradiddle/Songs directory for Windows, mod content will be sought for in the driectory Documents/Paradiddle/Mods. 