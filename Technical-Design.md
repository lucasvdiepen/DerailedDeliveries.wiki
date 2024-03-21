This is the technical design for game mechanics of Derailed Deliveries.

* Framework
  * [PlayerMovement](#player-movement)

## Player Movement
Player movement will work by saving a Velocity Vector2 value that is constantly applied onto the player's RigidBody. The PlayerMovement will listen to the InputParser and keep the Velocity value up to date using the InputParser's Joystick input.