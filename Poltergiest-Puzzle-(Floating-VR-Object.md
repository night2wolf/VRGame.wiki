This is an early configuration of how we can use VRTK Object Snapping to create a simple VR puzzle of finding the snap location for an individual object. Waving objects around in the air looking for the snap location will hopefully create a ghostly gesture of a poltergeist while serving as a puzzle.

## Object Itself
The object will need the following VRTK Components to function:
 - VRTK_SwapController Grab Action
 - VRTK_Fixed Joint Grab Attach
   - Precision Grab [Checked]
 - VRTK_Interactable Object
   - Grab Attach Mechanic Script [This Object]
   - Secondary Grab Action Script [This Object]
 - Collider
 - Rigidbody

## Snap Location
This is the location the object will snap to when it is brought within range.
The Object Structure is as follows:
 - ### [Object] SnapPointParent
   - #### [Components]
     - Collider {Trigger}
     - Rigidbody {Is Kinematic}
     - VRTK_Snap Drop Zone
       - Highlight Object Prefab [Object Itself]
       - Snap Type Use Parenting
       - Snap Duration [Animation time to snap object]
       - Valid Object List Policy [This Object]
     - VRTK_Policy List
       - Element X [Tag to identify object allowed to snap here]
     - Spring Joint
     - VRTK_Outline Object Copy Highlighter
   - ### [Object] HighlightContainer
      _Empty Object to house the two child objects._
     - ### [Object] HilightObject {Unchecked}
       - #### [Components]
         - Mesh Filter
         - Mesh Renderer
           - Materials {Element 0: Lights}
     - ### [Object] EditorHighlightObject
       _For Editing Purposes_
       - #### [Components]
         - Mesh Filter
         - MeshRenderer
           - Materials {Element 0: SnapDropZoneEditorObject}