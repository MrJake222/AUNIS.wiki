# Console commands

> [] means optional argument, () means required argument.

* _/sgquery_ [dimID]<br>
Querying all Stargates in the world.

* _/sgcloseall_ [world or "force"] ["force"]<br>
Closing all gates in world/dimension.<br>
World can be "world" to limit closing to the current player's dimension, a dimension id or can be skipped for no dimension limit. You can force close the not initiating gates from *1.8*.

* _/sggivepage_ (glyph)x6 [7th or biome] [biome]<br>
Gives the player a Notebook Page with given address and biome color. Glyphs should be space-separated and given in english. **If glyph name contains space it should be written with a "-".** The "biome" argument determines the color of the *paths* on the item. Possible values:<br>
[[images/page_biome_values.jpg]]<br>

* _/sgsetaddress (glyph)x7<br>
Sets the gate's address to given value. The player should be pointing at the Stargate Base to be able to perform the command. Glyphs should be space-separated and given in english. **If glyph name contains space it should be written with a "-".**

* _/sgprepare_<br>
**PLEASE DON'T USE IT ON YOUR VALUABLE WORLDS IT'LL BRICK THEMB**<br>
Prepares the targeted(looking at) TileEntity to be saved as a structure. Currently supported blocks:
  * Stargate Base - removes it's address.

* _/sgdebug_<br>
This is my helper command. I use it for debugging and I don't want to remove and readd this every single time. Please don't call it.