This is the functional design for game mechanics of Derailed Deliveries.

## Train controller
Players use the train vehicle to transport themselves and their collected packages from station to station. The train can move forward and backward using seven different gear levels. These gears consist of:

* High
* Medium
* Low
* Neutral
* Low_Reversed
* Medium_Reversed
* High_Reversed

Each gear has an assigned acceleration value to make the train go faster or slower. At the highest gear the speed of the train will eventually balance out against a configurable friction value to make sure the train will not accelerate forever.

Players have the ability to control the train using the in-game control panel in the front train cabin. The control panel consists of two buttons and a lever that all can interact with to control the train.

* Left button puts the train in a lower gear.
* Right button puts the train in a higher gear.
* Middle switch to choose the next rail split direction.

## Train doors
The doors in the train will automatically open when a train arrives at a station and the train is slowing down on the neutral gear. When the train leaves a station, the doors will try to automatically close when the speed of the train is higer than a predifined threshold.

## Rail splits
The train does not just ride on one long connected rail track, there are some rail splits. The train can change from track on one of these rail splits. This has a big impact on the gameplay because some rail splits will randomly be marked as "bad splits". When the train goes on one of these "bad splits" all possible [train damageables](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Functional-Design#damageables) inside the train will take extra damage and the camera will shake more intensely. It is the players job to plan ahead and constantly choose the correct rail split.

## Camera controller
The camera is resposible to look at every character at all times, this is done by adding all players to a target group where the average center position is calculated. The camera follows this center point and will automatically adjust its field of view to make sure every player is being rendered regardless of distance between players.

## Camera shaker
The camera shaker add a little bit of random shaking to the camera when the train is moving to emphisize the movement of the train more. The amount of shaking is being scaled with how fast the train is going. 

When the train goes on a bad rail split, the camera shaker will intensify the shaking quite a bit (configurable) to let the players know they are on a bad rail split. 

## Audio system
The AudioSystem class is responsible for playing various sounds effects at any time. The audio system creates an audio clip everytime a sound effect is being played. This will prevent the audio from clipping when there would only be one single source for the audio. 

We have the option to add multiple sound clips to a sound effect type, this will allow for a more randomized result since a random clip will constantly be chosen. If there is only one single clip, we can also randomize the pitch level of the chosen sound clip which will also create a a more randomized result.

The audio system can also play songs and will apply a cross fade to them if needed for a smoother transition.

## StateMachine
The StateMachine is responsible for switching to states, going back states and enabling and disabling corresponding UI. States can also be a child of another state. By doing that, the parent state will still be enabled and have all the corresponding UI enabled. This is useful for when you want to add additional UI to the parent state.

### States
All states in the game are:
* Main Menu State
* Game State
* Score State
* Lobby State
* Join State (child of Lobby State)
* Host State (child of Lobby State)

## Player Manager
The player manager keeps track of all players in the session and spawns new players when requested. The maximum number of players in a session is 6. A random available player character model will be picked when spawning. Players can never get the same character model.

## Object Parenting System
The object parenting system is keeping track of where objects should be parented to. For example, when the player is inside the train the player should be parented to the train, so it moves accordingly. The train has 3 different parenting objects, since it has 3 cabins which move and rotate individually. This system is also used when placing grabbables down.

## Input Parsers

### Player Input Parser
The player input parser keeps track of the input the player sends in game.

This includes:
* Moving (left joystick)
* Interact (A button)
* Use (X button)

### Player Lobby Input Parser
The player lobby input parser keeps track of the input the player sends during the lobby state.

This includes:
* Any button to join the game
* Leave (B button)

When the input device is disconnected, the player will automatically be removed from the session. This will only happen during the lobby state, not during the game state.

## Coal Oven
The coal oven must be enabled to be able to drive the train.

The oven has 100 health which decreases 1 per second only when the train is moving. When the health reaches 0 the oven will be disabled, and the train will slowly stop moving.

To keep the oven enabled players have to insert coal. When inserting coal, the amount of coal in the oven is increased by 10 and can hold a maximum of 100 coal. The coal burns at 0 coal per second when idle. The burn rate increases by 0.25 each gear.

Coal can be picked up from the coal pile when in interactable reach. The player can not pick up coal when holding another item.

To enable the oven the player has to be in interactable reach and use the Use button. The oven can only be enabled when it contains more than 0 coal, has more than 0 health and the player does not hold any items.

Popups:
* Coal amount bar popup (only visible when player is in reach)
* Coal popup (only visible when the oven is low on coal)
* Repair popup (only visible when the oven needs to be repaired)
* Match popup (only visible when the oven is disabled and needs to be enabled)

## Damage and Repair System

### Damageables
Damageables have configurable health and can be set up to allow negative health. We have 3 types of damageables:
* Damageable
  * This is the most basic and only holds the health value and has basic taking damage logic.
* Train Damageable
  * This is responsible for decreasing health when the train is moving at a configurable damge interval.
* Box Damageable
  * This includes custom functionality for the box package. This can only take damage when it is a child of the train.

### Repairables
All interactables can add functionality for making it repairable. When repairing a damageable the health is reset to the initial amount. When repairing a train damageable the damage interval is also reset.

All repairables also have a repair popup. The popup has two stages:
* Low health (blue color) (needs to be repaired soon)
* Critical low health (red color) (needs to be repaired immediately)

If the player does not repair in time, there will be a penalty which can be defined for each repairable individually.

All repairables in the game are:
* Shelf
* Coal Oven

## Hammer
The player can only repair repairables when the hammer is grabbed. There is only one hammer inside the train. The player can use the hammer by being in interactable reach with a repairable interactable and using the Use button. The hammer can never leave the train. If the player moves outside of the train with the hammer, the hammer is teleported back to its original position.

## Basic Button
The basic button can be used to easily add new UI button functionality. The basic button handles all logic needed for buttons.

## Text Updater
The text updater is a simple class which replaces tags in text. For example when we have `Current Score: [score]` the `[score]` tag will be replaced with the current score.

This class can also be used with multiple tags within a single string.

## Trigger Area
The trigger area can be used to detect collisions with other colliders. You can specify what class is required to be on the colliding object.

For example, this system is used for the player popup trigger activator. Popups will look in their range for any colliding objects with a player class. If a player is in reach the popup will be enabled.

## Lobby
The lobby state is where players can host or join a session. Players can host a session over LAN. And players can join a session over LAN. This means multiple devices can be used to join in one session when on the same network.

Only the host can decide when to start the session.

Input devices can only be connected during the lobby state. It does not matter how many input devices are connected to a single device in the session. The limit of input devices is 6 per session. When the game has started no new input devices can connect.

## Popup System
All popups have basic functionality such as a fade in and a fade out. In addition to that popups can also hover up and down. Lastly all popups rotate towards the camera, so that it is always visible. This is all configurable in the editor.

All popups in the game are:
* Coal popup
* Coal amount bar popup
* Match popup
* Repair popup
* A button interact popup
* X button use popup
* Doors open/close popup

## PlayerMovement
The **PlayerMovement** consists only of the input of the player's joystick. The input will be passed along to the **PlayerMovement** and updates every networking Tick.

## Interactable System
The Interactable system works with a base class that can be extended upon and given different functionality based on what the **Interactable** is supposed to represent. **Interactable**s have a variant that is **Grabbable** and **UseableGrabbable**. The **Grabbable** can of course be grabbed and the **UseableGrabbable** can be used on other **Interactable**s based on if this is set in the class.

### `Interactor` **class** <br>
The [Interactor](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Player/Interactor.cs) class is the players key to interacting with all interactables. This is the class that looks for other objects that are of type [Interactable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Interactable.cs) and call interaction functions on it.

### `Interactable` **class** <br>
The [Interactable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Interactable.cs) class is the base class for all interactions. This class is expanded upon by many other classes that inherit it. This is also the base class that the [Interactor](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Player/Interactor.cs) calls to.

#### `ShelfInteractable` **class** <br>
The [ShelfInteractable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Interactables/ShelfInteractable.cs) is the class that can hold other [UseableGrabbable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Grabbables/UseableGrabbable.cs) objects and also can let them be taken out. These classes can still have additional functionality but they can all be held by the Shelf.

#### `ExitInteractable` **class <br>
The [ExitInteractable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Interactables/ExitInteractable.cs) class is an interactable that the players interact with to end their session. When a player interacts with the interactable they despawn. When all players are despawned the session concludes and the players get send to the scorescreen.

#### `TrainDirectionLeverInteractable` **class** <br>
The [TrainDirectionLeverInteractable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Interactables/TrainDirectionLeverInteractable.cs) is a class used for the level in the front of the train that changes the steering direction of the train.

#### `TrainSpeedButtonInteractable` **class** <br>
The [TrainSpeedButtonInteractable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Interactables/TrainSpeedButtonInteractable.cs) is a class used for the buttons in the front of the train that changes the current gear the engine is in. There is one for reducing/reversing throttle and one for adding throttle.

#### `DeliveryBeltInteractable` **class** <br>
The [DeliveryBeltInteractable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Interactables/DeliveryBeltInteractable.cs) is a interactable that players can interact with while holding a [BoxGrabbable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Grabbables/BoxGrabbable.cs). This way they can put the box on the belt and they will be rewarded points if this was the destination of the box.

#### `CoalPileInteractable` **class** <br>
The [CoalPileInteractable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Interactables/CoalPileInteractable.cs) class is a class that is used as a source for players to grab [CoalGrabbable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Grabbables/CoalGrabbable.cs)s from. These can be used to fill the coal oven.

#### `CoalOvenInteractable` **class** <br>
The [CoalOvenInteractable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Interactables/CoalOvenInteractable.cs) class is a class that will accept the CoalGrabbable class as input and add fuel to the engine of the train. Players can keep the engine going this way and when they don't the engine will turn off and they will have to restart it.

### `Grabbable` **class** <br>
The [Grabbable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Grabbables/Grabbable.cs) class is a class that can be grabbed by players. This class mainly holds the functionality of the grabbing mechanics. It also is the base class for the [UseableGrabbable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Grabbables/UseableGrabbable.cs).

#### `UseableGrabbable` **class** <br>
The [UseableGrabbable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Grabbables/UseableGrabbable.cs) class is a class that extends the [Grabbable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Grabbables/Grabbable.cs) class and makes it a useable interactable. This mainly means that it can be used on other interactables. For example the following classes:

#### `CoalGrabbable` **class** <br>
The [CoalGrabbable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Grabbables/CoalGrabbable.cs) is a class that represents the coal that needs to be put in the oven of the train to keep running.

#### `HammerGrabbable` **class** <br>
The [HammerGrabbable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Grabbables/HammerGrabbable.cs) is used to repair other damageable items and interactables. For example when the shelves break they would need to be repaired with the hammer.

#### `BoxGrabbable` **class** <br>
The [BoxGrabbable](https://github.com/lucasvdiepen/DerailedDeliveries/blob/develop/Assets/Scripts/Framework/Gameplay/Interactions/Grabbables/BoxGrabbable.cs) class is used to represent a delivery that needs to be delivered. They have a destination and need to be delivered on a delivery belt.
## LevelTracker
The **LevelTracker** generates all the packages on the stations and sets the labels on them and the **TrainStation**s. This is done based on settings that are set beforehand and can be changed to suit a level. When a player delivers a package the **LevelTracker** checks if it is the correct destination and adds the points or penalty based on if it was the correct destination. The points that are added consists of a settable bonus or a settable penalty. If it was the correct destination the Health of the package is also added to the total score of the players.

## Timer
The **Timer** starts as soon as the level starts and will keep counting down. When the players arrive at a **TrainStation** that hasn't been visited before they get a bonus amount of time that is set before hand. When the timer is under a settable threshold of 2 minutes the game enters **Chaos Mode**. The repairables get damaged faster and fuel runs out quicker. They will exit **Chaos Mode** when they are above the threshold by getting a time bonus from a **TrainStation**. If time runs out, the players fail and they are sent to the score screen.

## Map
The **Map** is a popup that players can view by standing in range. The map showcases the many upcoming locations of stations and splits that tracks have and which of those tracks are faulty/damaged. Your own location is represented as a red dot that's moving towards the next target and moving along the tracks.