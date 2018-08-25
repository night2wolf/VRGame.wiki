## Necessary Elements
 ### [VRTK_SDKManager] (Prefab)
  - Houses the VRTK_SDKSetups Object that handles detection of what platform the user is using.
  - Located in the Prefabs folder in the VRTK/Examples/ExampleResources/ShareResources/Prefabs

    **[VRTK_SDKSetups]**
      - Houses the SDK Prefabs for the different VR Devices
      - This includes a VR Simulator for those of us without VR. You can still test VR things if you want.

    **SDKSetupSwitcher**
      - UI Element that allows for switching between SDKs.

 ### [VRTK_Scripts]
  - This is where we will actually make changes to the controllers that the player is using.
    - This is where the models that will represent the controllers will be connected.
  - Prefab can be located: Assets/Prefabs
    - (JC) I pulled this prefab from an example project in the VRTK examples.

    **[XControllerScriptAlias]**
     - This game object houses all of the VRTK components that make up all of the example intereactions. We may not need all of them but it is a good place to start.
     - Plug these into the VRTK_SDKManager as the _Script Aliases_ for the left and right controller.

## Notes
Pulling these prefabs into an empty scene and following the details listed should ensure you have a working VR player setup.