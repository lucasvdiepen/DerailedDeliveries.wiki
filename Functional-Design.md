This is the functional design for game mechanics of Derailed Deliveries.

* [Player Controls](##player-controls)
* [Interactables](#interactables)
* [Freezing](#freezing)
* [Train Layout](#train-layout)

## Player Controls
The user can control their character with some simple input actions using a gamepad controller. We want to keep the number of input actions low to make sure it's easy and intuitive to move a player. That's why there are only two different input actions used for gameplay.
* Both joysticks allow the character to move horizontally.
* The south or west button on the gamepad (Xbox A and X button, Playstation X and square button) is used to interact with the different interactables.


## Interactables
* [Train Coal Oven](#train-coal-oven)
* [Train Controls](#train-controls)
* [Window Shutters](#window-shutters)
* [Boxes and Shelves](#boxes-and-shelves)
* [Stool](#stool)

### Train Coal Oven
The coal oven of the train powers the train and keeps it warm. The oven needs to be replenished in order for the train to keep moving and to avoid the train [Freezing](#freezing). For example in [BronzeBeard's Tavern](https://store.steampowered.com/app/2422870/Bronzebeards_Tavern/) where the tavern is powered and needs to be replenished or the power will cut. The coal that is used to replenish the oven can be found in either one of the storage carriage's meaning player's will have to move back and forth to replenish the oven fully.

![BronzeBeards Tavern inspiration](https://media.rawg.io/media/resize/1280/-/screenshots/f3c/f3c2c954bbbd69a64a04881ff1ba2d72.jpg)

### Train Controls
The train controls consists of 3 levers; from left to right 1 for backwards throttle(vertically placed), 1 for steering(horizontally placed), 1 for forwards throttle. The 2 levers are for adding throttle forward and backward, much like the controls for train in [Rust](https://store.steampowered.com/app/252490/Rust/). All throttle levers are holding interact to add throttle and the steering lever is a toggle lever. When adding throttle forwards it is not changed unless the backwards lever is held to reduce throttle. When there is no throttle and the backwards lever is held it will add throttle to go backwards. This will all be visualised on a small UI either on screen or next to the train inputs.

![Rust Train](https://media.discordapp.net/attachments/1219565954254639175/1219578757208215622/image.png?ex=660bd03a&is=65f95b3a&hm=3e09d501612afb42e540d4dcc9a3e7af71ccfd8c5ae777651193b239a43a5d80&=&format=webp&quality=lossless&width=507&height=350)

### Window Shutters
The train carriage have wooden window shutters, these can be opened and closed by a player and can accidentally open when driving on unstable terrain or by pure chance. When a Shutter is open it will cool down the carriage and start [Freezing](#freezing).

![Old Wooden Shutters Reference](https://i.pinimg.com/736x/8d/8f/54/8d8f54dcbe127e51a3a0de0f63238c5f.jpg)

### Boxes and shelves
Boxes can be picked up by a player using the interact button, the box will snap into the player's hands and can be put back down by pressing the interact button once more. When a player is holding a box they can not interact with other interactables. When a player is holding a box and stands infront of a shelf they can drop the box and it will snap into the bottom shelf, when that spot is taken it will snap on the top shelf.

### Stool
A stool can be used to get a box from the top shelf. Player's are able to pick them up like a box by interacting and placing them. Walking against a stool will cause the player to step up on the stool facing the angle they walked from. Taking inspiration from Last Train Outta' Wormtown's take on the Stool.

![Last Train Outta' Wormtown Stool](https://static.wikia.nocookie.net/lasttrainouttawormtown/images/5/50/Stool.png/revision/latest?cb=20230719052847)

## Freezing
When the oven isn't running or the shutters aren't closed, the carriages start to cool down and freeze. If there are more shutters open the process speeds up meaning factors stack. This will eventually effect a player's controls and make the floor slippery. We take inspiration from Minecraft where a player's movement control on ice is reduced but not gone, aiming for an annoying/hindering effect while still technically being able to get tasks done.

![MinecraftIceBehaviour](https://github.com/lucasvdiepen/DerailedDeliveries/assets/69904873/9b852c9b-7e0b-49c2-aff4-31b29dfb838b)

All rights reserved to [Microsoft](https://www.microsoft.com/). Only used for inspiration.

## Train Layout
The train has 1 control room and 2 compartments. Inside the control room there are controls for moving the train and the coal oven to power the train. Inside the compartements there are interactables like the shelf, map, doors, stool and coal. This is a sketch of the side view and a top down view:
![20240319_132338](https://github.com/lucasvdiepen/DerailedDeliveries/assets/49072755/b5e59644-83e3-4358-af38-1b0f63cb9de0)
