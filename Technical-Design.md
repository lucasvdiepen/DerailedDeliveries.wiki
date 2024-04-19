This is the technical design for the game mechanics of Derailed Deliveries.

* Framework
  * [Player Movement](#player-movement)
  * [Player Interactions](#player-interactions)

## Player Movement
Player movement will work by saving a Velocity Vector2 value that is constantly applied to the player's RigidBody. The PlayerMovement will listen to the InputParser and keep the Velocity value up to date using the InputParser's Joystick input.

## Player Interactions
Player Interactions will be detected using a hitbox in front of the player. When a hitbox intersects we check if it is an Interactable and add it to the list to interact with. When we interact with an Interactable we call to the Interactable's base function that holds all functionality. Other classes with different functionality can inherit from the base class and add additional functionality. This would be needed for something like the grabbable objects.

## Train
Since the train is a fairly large epic, the underlying components are divided here in this document.
 ### Rails
The train needs rails to ride along. We use [Unity Splines Tool](https://docs.unity3d.com/Packages/com.unity.splines@2.5/manual/index.html) to easily draw a path for the rails to be instantiated on. We use the splines built-in component [`SplineInstantiate`](https://docs.unity3d.com/Packages/com.unity.splines@2.5/manual/instantiate-component.html) which automatically takes care of the rotation, scale, and placement of each rail segment. Using this spline tool we can build level layouts very fast and easily. 

<img src="https://github.com/lucasvdiepen/DerailedDeliveries/assets/70685433/728c6bde-e490-4aa1-afeb-17dd7fa34524" width="600" height="250">

 ### Controller
To move the train along the spline track (aka the rails), the train keeps track of a float value called `DistanceAlongSpline`. This value is always clamped between 0-1 (because the spline line data is already claimed between 0-1)

 ### Engine

