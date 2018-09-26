# Object Hierarchy
- ## CandlePuzzle
  > Empty Object
  - ### Candle
       > - MeshRenderer
       > - Collider
       > - Rigidbody
       > - VRTK_Interactable Object _[Attach Grab Component Here]_
       > - VRTK_Track Object Grab Attach _[Snap Handle Attached Here]_
       > - Puzzle Manager  [See Details Below]
       > - Flame Mechanics [See Details Below}

    - #### Flame Particles 
       > - Duration: 10
       > - Start Size: .09
       > - Start Lifetime: 5]
       > - Shape: Sphere, Radius: 0.019
      - FlameTrigger
        > - Collider{Trigger}
      - RelightTrigger
        > - Collider{Trigger}
    - #### SnapHandle
      > - Empty Object
  - ### PuzzlePoints
    > - Empty Object
    - #### Point Game Objects
      > - MeshRenderer
      > - Collider{Trigger}
      > - Puzzle Piece [More Information Below]
  - ### Debug Animation (Particle System)
    > This was added just to give visual feedback on puzzle completion



## Puzzle Manager (Script)
This script is located in the scripts folder. Add the script as a component to the proper object in the hierarchy and fill out the following:
- #### Intractable Object Script
    > Drag the candle object into this slot. The script uses this reference to listen for the interaction.
- #### Completion Animation
    > Used for debugging. Drag the Particle System at the bottom of the hierarchy here for visual feedback for test completion.
- #### PuzzlePieces
  - #### Size
    > Insert the number of pieces for this puzzle.
  - #### Element X
    > Insert each object containing the Puzzle Piece component into these slots.
  - #### Puzzle Trigger
    > Insert the FlameTrigger object here, this is used for detecting when the objects collide for point activation.
  - #### Puzzle Activated
    > Added for debugging.
  - #### Rotation Modifier
    > The a number the is multiplied by the current number of activated puzzle pieces. Meant to adjust difficulty

## Flame Mechanics (Script)
Attach this script to the candle to configure the blow out mechanic for the candle.
- #### Flame Object
  > Insert the Flame Particles Object that will be blown out.
- #### Flame Velocity Limit
  > This is how fast the candle can move without blowing out. Currently this is being set to 3.

## Puzzle Piece (Script)
Attach this script to each point that needs to be touched by the flame in the puzzle.
- #### Is Activated
  > Bool used for debugging. Check to set the point as activated (being touched by the flame).