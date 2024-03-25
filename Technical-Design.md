This is the technical design for game mechanics of Derailed Deliveries.

* Framework
  * [Player Movement](#player-movement)
  * [Player Interactions](#player-interactions)

## Player Movement
Player movement will work by saving a Velocity Vector2 value that is constantly applied onto the player's RigidBody. The PlayerMovement will listen to the InputParser and keep the Velocity value up to date using the InputParser's Joystick input.

## Player Interactions
Player Interactions will be detected using a hitbox infront of the player. When a hitbox enters we see if it is of type Interactable and add it to the list to interact with. When we interact with a Interactable we call to the Interactable's base function that holds all functionality. Other classes with different functionality can inherit from the base class and add additional functionality. This would be needed for something like the grabbable objects.