## Player Controls
The user can control their character with some simple input actions using a gamepad controller. We want to keep the number of input actions low to make sure it's easy and intuitive to move a player. That's why there are only two different input actions used for gameplay.
* Both joysticks allow the character to move horizontally
* The most down button on the gamepad (Xbox A button, playstation X button) is used to interact with the different interactables.


## Interactables
* [Train Coal Oven](TrainCoalOven)
* [Train Controls](TrainControls)
* [Window Shutters](WindowShutters)
* [Box Shelves](BoxShelves)
* [Stool](Stool)

### [Train Coal Oven](TrainCoalOven)
The coal oven of the train powers the train and keeps it warm. The oven needs to be replenished in order for the train to keep moving and to avoid the train freezing. For example in BronzeBeard's Tavern where the tavern is powered and needs to be replenished or the power will cut.
![BronzeBeards Tavern inspiration](https://media.rawg.io/media/resize/1280/-/screenshots/f3c/f3c2c954bbbd69a64a04881ff1ba2d72.jpg)

### [Train Controls](TrainControls)
The train controls consists of 2 buttons and a lever. The 2 buttons are for inputting power for forward and backward, much like the controls for train in Rust. When the forwards button is held we add throttle forwards and it is not changed unless the backwards button is held to reduce throttle. When there is no throttle and the backwards button is held it will add throttle to go backwards.
![Rust Train](https://media.discordapp.net/attachments/1219565954254639175/1219578757208215622/image.png?ex=660bd03a&is=65f95b3a&hm=3e09d501612afb42e540d4dcc9a3e7af71ccfd8c5ae777651193b239a43a5d80&=&format=webp&quality=lossless&width=507&height=350)

### [Window Shutters](WindowShutters)
The train carriage have wooden window shutters, these can be opened and closed by a player and can accidentally open when driving on unstable terrain or by pure chance. When a Shutter is open it will cool down the carriage and freeze the floor making it difficult for a player to navigate on a moving frozen floor. We aim to mimic the effect that is seen and felt by a player in New Super Mario Bros. Wii. 
![New Super Mario Bros. Wii ice slip](https://c10.patreonusercontent.com/4/patreon-media/p/post/27986742/b0af85dec50f4efa8d02c45c4f737d0b/eyJwIjoxfQ%3D%3D/1.gif?token-time=1712102400&token-hash=fB9Dedr-q2KApWX7OE6oB720HklR2SsOlwph9TlZHHg%3D)