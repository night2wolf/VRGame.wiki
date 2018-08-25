To get the VR Player teleporting, you will need the [VRTK_Scripts] Prefab in your project. It contains the _Teleporter_ GameObject that is detailed bellow.


### [VRTK_Scripts]
 - Teleporter (GameObject)
   - VRTK_Height Adjust Teleport (Script)
     - I've left this component with the default settings. Seems to work fine.
     - Ensure the Teleporter game object is linked to the _Target List Policy_
    - VRTK_Policy List (Script)
      - Operation
        - Weather to **Include** or **Exclude** the Check Types in Teleporting
      - Check Types
        - What to check when deciding if you can teleport
        - Tag, Script, Layer
      - Size
        - Number of Different labels to check for
        - Elements are the labels or scripts you wish to check for.

### Connected Components
  **XControllerScriptAlias**
  - [VRTK_Scripts]
    - VRTK_Pointer
      - Destination Marker Settings
        - Target List Policy = _Teleporter_ (GameObject)