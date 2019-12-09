First of all, we need a item class that we will use to declare and manage all our objects.
Item class has these variables: sprite, text, a boolean indicating whether it's being picked up and a boolean indicating whether it's being used.
Next We will manually drag the sprite and text of items into the inventory in the inspector, so that while browsing and selecting items, we're able to see items' images and titles.
To do this, we simply declare a series of public arrays with the size of the number of slots available. Then in code we manipulate whether something is visible by setting xxx.enabled=true/false.

To use the item, the logic is simple is straightforward: after picking up the item, the bool beingPickedUp is set to true and the item will be passed to the inventory as a GameObject which will pass all its sprites and functions and will be enabled to visible to the player. To use the item, the bool beingUsed will be set to true, triggering related functions.

 
 
