# Overview
In order to migrate away from the [previous way](http://guegan.de/mari0doc/custom_tiles.php) of handling tiles and make the format more universal, here is the proposed specifications of a new JSON format.

As part of giving the properties more universality, whenever something claims to be a `direction table` that means that the lua that represents it will be `{0, 1, 0, 1}` and the json would be `[false, true, false, true]` where each element, in order, corresponds to the **north**, **east**, **south**, and **west** face of a block.

It is very confusing for the bottom side of a block to act like a coin and for the top side to be solid so please try not to exploit these behaviors or else you'll make people mad.

# Properties
* **Solid** `direction table` _default: true_ If true, things will collide with this block's face. If a given face is marked as non-solid the player will be able to enter the block from that direction. Once inside the block, the player will be able to leave from any direction. Setting the left side to be non-solid and the right to be solid will allow the player to walk through it from left to right but will prevent him from re-entering from the right.
* **Visible** `boolean` _default: true_ If false, this block will not be visible but will retain its other properties.
* **Breakable** `direction table` _default: false_ If true, super mario and koopa shells will destroy this block on this face.
* **Coin** `boolean` _default: false_ If true, will give the player a coin when touched.
* **Portalable** `direction table` _default: true_ If false, the player will not be able to place portals on this block's face nor will this block's face be usable to host neighboring portals.
* **Mirror** `direction table` _default: false_ If true, portals shot at a given face will reflect at the angle they are shot from.
* **Grate** `direction table` _default: false_ If true, portals will be able to enter and leave through faces set as grates.
* **Water** `boolean` _default: false_ If true, players inside this block will be swimming.
* **Hurt** `direction table` _default: false_ If true, will hurt players that collide with the block from that direction.
* **Foreground** `boolean` _default: false_ If true, this block will be in front of things.
* ~~**Platform**~~ This property could be reduced to the solid property.
* ~~**Bridge**~~ This property could be remade with triggers.