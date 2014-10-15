# Overview
In order to migrate away from the [previous way](http://guegan.de/mari0doc/custom_tiles.php) of handling tiles and make the format more universal, here is the proposed specifications of a new JSON format.

As part of giving the properties more universality, 

# Properties
* **Solid** `boolean` _default: true_ If true, things will collide with this block.
* **Visible** `boolean` _default: true_ If false, this block will not be visible but will retain its other properties.
* **Breakable** `boolean` _default: false_ If true, super mario and koopa shells will destroy this block.
* **Coin** `boolean` _default: false_ If true, will give the player a coin when touched.
* **Portalable** `boolean` _default: true_ If false, the player will not be able to place portals on this block nor will this block be usable to host neighboring portals.
* **Mirror** `boolean` _default: false_ If true, portals shot at a given face will reflect at the angle they are shot from.
* **Grate** 
* **Platform**
* **Water**
* **Bridge**
* **Spike** `boolean table` 
* **Foreground** 