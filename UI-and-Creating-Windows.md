### UI Interactions: 
You can make any actor you create in your mode interactable with Paradiddle's UI. This means that these actors will be hovered on/off, grabbed and released. To do this you will have to implement the interaction interface we provide in the shared clasess and make the mesh/collider that is going to handle the interaction block the collision channel we use for laser interaction. This is done by requesting the collision channel through the communication subsystem and setting a response to it.
Here are some visuals from an example case you can find in Game/TestMod/Drums/TestMod_Snare:

(Note that this interaction interface is included by default for all custom drums, see [Custom Drums](Custom-Drums) section for more details)

![Img Uiinterface01](Images/img_uiinterface01.png)

And the interface function implementations in blueprint are as follows:

![Img Uiinterface02](Images/img_uiinterface02.png)


### Mod UI and Creating A Paradiddle Window for Your Mod

For a mod with a single feature, you wouldn't have to come up with a UI solution since every mod gets assigned a toggle which can be used to switch this feature on and off. However, as your mod gets more sophisticated and content-rich you will have to let the users navigate through the mod content and make choices. You may use Unreal Engine's UI widgets for this purpose. Paradiddle's laser pointer will allow the user to hover over and click Unreal Engine buttons and use any other interactable similarly. You can find a menu built in the Test Mod. (ModMainMenuWidget)

Any menu or other form of UI should be accessible by the users. You can create interactable actors as mentioned previously and attach your UI assets to these actors. Users will then be able to grab and position you mod menu to their convenience. A more sophisticated solution is to access Paradiddle's Window class by inheriting from PDMUIWindowBase. This class allows you to place your mod assets on a Paradiddle window. An example application of this method can be found in TestMod (TestModMainUIActor).

It is also undesirable, especially in VR applications to have persistent UI elements. Thus, there should be a way to switch UI visibility. You can set HasSwitchableUI boolean to true in you Mod Manager class to have a UI switch button assigned to your mod. An event will then be called in your Mod Manager class whenever this button gets clicked. You can use this event to keep track of and adjust your UI visibility state.