First of all, we need an item class that we will use to declare and manage all our objects.
Item class has these variables: sprite, text, a boolean indicating whether it's being picked up and a boolean indicating whether it's being used.
Next, We will manually drag the sprite and text of items into the inventory in the inspector, so that while browsing and selecting items, we're able to see items' images and titles.
To do this, we simply declare a series of public arrays with the size of the number of slots available. Then in code, we manipulate whether something is visible by setting xxx.enabled=true/false.
(Using the same technique we highlight the slot that's being selected: make the background image blue if the slot is being viewed.)

To use the item, the logic is simple and straightforward: after picking up the item, the bool _beingPickedUp_ is set to true and the item will be passed to the inventory as a GameObject which will pass all its sprites and functions and will be enabled to visible to the player. To use the item, the bool _beingUsed_ will be set to true, triggering related functions.
For example, when we use the key item, a boolean will be set to true and passed to the door trigger function, as if saying "it's ok to open the door now", and then if the player is inside the door trigger and presses F, the door would open. It's all really simple logic and mostly about passing booleans to different scripts, which is done by dragging GameObject in the inspector and use getComponent to get the scripts.



 
 
