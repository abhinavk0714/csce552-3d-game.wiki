Technical Design
* Game Engine to be used: Godot
* Scene State Diagram
* Game Object/Component Diagram
* Game Object List
  * Player (Contains a ball to roll upon and a frog character to "move" it. Ball will roll according to platform orientation. Frog will respond to the balls movement and follow a walking animation in order to stay on top as it rolls)
  * Platform (3 variants depending on the level of player control)
    - Biaxial (rotates in both pitch and roll directions)
    - Uniaxial (rotates along pitch xor roll directions)
    - static (no rotation | relies on a preset orientation or player momentum gained from interactions with other platforms to move the player)
  * Walls (connected to their respective platform in order to restrict player movement upon them at certain points)
  * Button (Broadcasts a signal upon interaction. This may be used as a trigger to remove an obstruction or reveal a hidden coin)
  * Barrier (A larger wall between platforms. May be toggled on or off by interaction with a corresponding platform's button)
  * Goal Button (Interacting with this ends the level and begins transition to the following)
* Component List & Flowcharts