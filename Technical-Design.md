This is the technical design for the game mechanics of Derailed Deliveries.

* Framework
  * [Train](#train)
  * [Level Tracker](#level-tracker)

* Gameplay
  * [Player Movement](#player-movement)
  * [Player Interactions](#player-interactions)
  * [Timer](#timer)

## Player Movement
The **PlayerMovement** works by listening to the event ```OnMove``` of the **PlayerInputParser**. The Vector2 ```_playerInput``` get's updated when the **PlayerInputParser** invokes the event ```OnMove```. The **PlayerMovement** updates the movement of the player's velocity every ```OnTick``` of the **TimeManager**.

## Player Interactions
Each player has a ```Interactor``` script on the player that uses a ```Physics.OverlapSphere()``` to retrieve ```Interactable```s infront of it when trying to interact. The ```Interactor``` can send a ```Interact(Interactor interactor)``` request to the ```Interactable```. Each ```Interactable``` can have their own implementation of the method.
 * Grabbables
    * **Grabbable and Shelves** <br>
**Grabbable**s are **Interactable**s that can be grabbed, these can be put into **ShelfInteractable**s. This is also the base class for **UseableGrabbable**s that are able to be used on other **Interactable**.
    * **UseableGrabbables and Interactable** <br>
Useable Grabbables are Grabbables that can be used on specific Interactable classes. These hold extra functionality to call back to the base Interact function on a Interactable but with passing itsself as a parameter and calling specific functionality. For example this is how we achieve a piece of coal (_UseableGrabbable_) that can be used on the train Oven (_Interactable_) to add fuel to the train.

## Train
Since the train is a fairly large mechanic, the underlying technical components are divided here in this document for an easier reading experience. More general info about the train mechanic in the [functional design](https://github.com/lucasvdiepen/DerailedDeliveries/wiki/Functional-Design#train-controls).

 * Controller <br>
     * **_Wagons_** <br>
The train consists of multiple wagons. We have to control the rotation and position of each wagon separately to make sure all wagons are traveling correctly after each other. A spacing value between wagons called `_wagonSpacing` is used to maintain a predefined amount of space between wagons when moving the whole train. We also have an `_wagonFollowDistance` value, which adds an overall position offset to all wagons, except the front wagon (this is used because the front wagon is way smaller than the other following wagon, this messes up the `_wagonSpacing`.

![train_wagons](./Images/TechnicalDesign/train.gif)

* 
     * **_Networking_** <br>
The train needs to be synced as close as possible between all remote clients and the server, that's why we are going to do the actual train moving using the Fishnet [OnTick callback](https://firstgeargames.com/FishNet/api/api/FishNet.Managing.Timing.TimeManager.html#FishNet_Managing_Timing_TimeManager_OnTick). This callback action is called whenever a tick occurs. We have the tick interval set at its default value, 30hz.<br> <br>Using the OnTick callback ensures that the train position is synced correctly. It is important to note that we can't use `UnityEngine.Time.DeltaTime` since we're not using the default Update loop anymore. That's why we have to use its equivalent [`TimeManager.TickDelta`](https://firstgeargames.com/FishNet/api/api/FishNet.Managing.Timing.TimeManager.html#FishNet_Managing_Timing_TimeManager_TickDelta) to smooth out the train movement over the game frames. <br><br>

* 
     * **_Movement_** <br>
To actually move the train along the spline track (aka the rails), the train keeps track of a float value called [`DistanceAlongSpline`](https://github.com/lucasvdiepen/DerailedDeliveries/blob/24b7d6609f5c52d85cbc8e23108248000ffbb6f7/Assets/Scripts/Framework/Train/TrainController.cs#L110).     This value is always clamped between 0-1 (because the spline line data is also claimed between 0-1) A constant velocity from the TrainEngine gets added to this value in the Fishnet OnTick callback to simulate movement.<br> <br>To get the next world position of the train, we evaluate the world position using [`Spline.EvaluatePosition`](https://docs.unity3d.com/Packages/com.unity.splines@2.5/api/UnityEngine.Splines.SplineUtility.EvaluatePosition.html) on the spline track to get an interpolated position value based on the time of the spline data (which in this case is `DistanceAlongSpline`)<br> <br>Same goes for the rotation of each wagon, which we can evaluate using [`Spline.EvaluateTangent`](https://docs.unity3d.com/Packages/com.unity.splines@2.5/api/UnityEngine.Splines.SplineUtility.EvaluateTangent.html) which returns an interpolated direction of ratio t (`DistanceAlongSpline`).

* Rails <br>
     * **_Rail tracks_** <br>
The train needs rails to ride along. We use [Unity Splines Tool](https://docs.unity3d.com/Packages/com.unity.splines@2.5/manual/index.html) package to easily draw a path for the rails to be instantiated on. We use the splines built-in component [`SplineInstantiate`](https://docs.unity3d.com/Packages/com.unity.splines@2.5/manual/instantiate-component.html) which automatically takes care of the rotation, scale, and placement of each rail segment. Using this spline tool we can build level layouts very fast and easily. 

<img src="./Images/TechnicalDesign/spline_manager.gif" width="600" height="250">

*
     * **_Rail splits_** <br>
The train needs to be able to switch between different rail tracks when it encounters a rail split in order to choose a new path. These different connected paths also need to be reversible from any point. Internally we keep track of **_two_** different types of rail split which we have defined as:
       
        *    **Branch splits** 
        *    **Funnel splits**<br>
<br>**Branch splits** splits takes a main track and branches it off into two different splits. Whereas **Funnel splits** takes two different splits and merges them into a single main track. As show here below in in the basic example image.

<img src="./Images/TechnicalDesign/RailSplitExample.png">

*
    * The train makes use of a rail split when the `DistanceAlongSpline` value exceeds `1f`, which means the train is at the end of its current spline. An internal counter called `_currentRailSplitID` gets incremented and keeps track of the ID of the current rail split. Which we can use to determine what type the current rail split is. Then we snap the train to the new rail split. <br><br> It's important to note that when the train switches from splines (rail tracks) the length of the new spline is likely wildly different from the old spline, this means the train will move either much slower or much faster. Also, the spacing between the wagons will be different. That's why we have to refresh the new spline length to maintain the same proportional train speed and wagon spacing. This will fix these issues because we take in the spline length in all train-related calculations like speed/velocity and wagon spacing. <br><br>The placement layout of a rail split has a big impact on how smooth the transition between rails tracks will be. The rails need to be carefully laid over each other at the exact same position to avoid visual snapping/jitter when transitioning between rail tracks as show in the image below.

<img src="./Images/TechnicalDesign/RailSplit.png">

## Level Tracker
The Level Tracker keeps track of the points and is the final destination for the points check before the **DeliveryBelt**. It also generates the packages when the level starts based on the ```LevelData```.
 * Generation
   * **Packages and labels** <br>
The **LevelTracker** holds a ScriptableObject that holds a List of **LevelData** structs that holds data for each **TrainStation**. This data is to decide how many packages get generated. The **LevelTracker** generates a ```StationLabel``` for each **TrainStation** and then proceeds to generate thhe amount of packages for each **TrainStation** that is defined in **LevelData** struct.
   * **Delivery Belt** <br>
When the player uses a Package on the DeliveryBelt and the Package's ```PackageLabel``` get's compared to the **TrainStation**'s ```StationLabel```. If these are equal the player's will receive the ```_succesfullDeliveryBonus``` plus the **BoxDamageable**'s ```Health``` as points, else they will receive the ```_incorrectDeliveryPenalty``` as points.

## Timer
The timer starts as soon as the game has entered the ```GameState```. The timer listens to ```TrainStationController```'s event ```OnParkStateChanged```. When the state ```Parked``` is true the the list ```_arrivedStations``` gets checked for this station's ```_stationID```. If this ```_stationID``` is not in ```_arrivedStations``` the timer get's the ```_stationArrivalTimeBonus``` added to the timer and the ```_stationID``` get's added to the ```_arrivedStations```.

## Map
The **MapManager** is a class that manages all the **MapTrack**s. The **MapTrack**s are classes that hold a list of **RectTransform**s ( variable named ```MapPath``` )that the **MapManager** ```Vector3.Lerp()```s the ```_mapIndicator``` between to represent the players train. When the **TrainController** of the train invokes ```OnTrackSwitch``` the **MapManager** finds a **MapTrack** that matches the track's **TrackID**, this **MapTrack** will be chosen as the current track and it's ```MapPath``` will be used to ```Vector3.Lerp()``` the ```_mapIndicator``` between.

 ## AudioSystem
The **AudioSystem** class is responsible for playing various sounds effects at any time. It makes use of our `AbstractSingleton` class to make it available from any other script by referencing `AudioSystem.Instance`. The audio system is capable to play and randomize sound effects and to play song tracks. Every sound effect is binded to a `AudioCollectionType`. Whe choose an enum instead of a string because an enum is strongly typed, which means we can easily see all the available sound types from any other class when trying to play a sound effect. 



