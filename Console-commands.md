# Console commands

> [] means optional argument, () means required argument.

* _/sgquery_ [`help`][(x y z) (x y z)] [dim=dimId] [map=mapName] [id=idNum] [page]<br>
Queries all Stargates in worlds.<br>
**Parameters:**<br>
`help` For in-game help,<br>
~~`page`~~*(pre 1.9.12)*, `givePage[=quantity]`*(1.9.12+)* To give user one page (or `quantity` pages), (requires `id`, `map` to be present),<br>
`[(x y z) (x y z)]` Starting and ending coords of the query,<br>
`dimId` Numerical ID of the dimension you want to get Stargates for,<br>
`mapName` Name of the map you want the addresses in. Not giving this parameter would result in only coordinates being shown. Can be one of [`milkyway`, `pegasus`, `universe`],<br>
`idNum` You can limit the displayed list to one Stargate by setting this to the index shown in front of each result.<br>

* _/sgcloseall_ [`help`][(x y z) (x y z)] [dim=dimId] <br>
Closes all Stargates.<br>
**Parameters:**<br>
`help` For in-game help,<br>
`[(x y z) (x y z)]` Starting and ending coords of the query,<br>
`dimId` Numerical ID of the dimension you want to get Stargates for, or `current`,<br>

* _/sggivepage_ (player) (map=mapName) [biome=biomeName] (Symbol)x8/6<br>
Gives the player a Notebook Page with given address and biome color. Glyphs should be space-separated and given in English. **If glyph name contains space it should be written with a "-".**<br>
**Parameters:**<br>
`player` Vanilla player selector or name,<br>
`mapName` Name of the map you want the addresses in. Can be one of [`milkyway`, `pegasus`, `universe`],<br>
`biome` Determines the color of the *paths* on the item.<br>
> [[images/page_biome_values.jpg]]<br>
>  Possible `biome` values.

* _/sgsetaddress_ (x y z) (map=mapName) (Symbol)x8<br>
Sets the gate's address to given value. Glyphs should be space-separated and given in English (case-insensitive). **If glyph name contains space it should be written with a "-".**<br>
**Parameters:**<br>
`(x y z)` Coordinates of the Base block, can be offsetted with `~`<br>
`mapName` Name of the map you want the addresses in. Can be one of [`milkyway`, `pegasus`, `universe`],<br>
**Examples:**<br>
`/sgsetaddress -786 4 -477 map=milkyway scorpius crater triangulum capricornus sextans sculptor aries corona-australis`<br>
`/sgsetaddress -786 4 -477 map=universe 1 2 3 4 5 6 7 8` *(since `1.9.12`, before use G1, G2...)*<br>

* _/sgprepare_<br>
**PLEASE DON'T USE IT ON YOUR VALUABLE WORLDS IT'LL BRICK THEM**<br>
Prepares the targeted(being looked at) TileEntity to be saved as a structure. Currently supported blocks:
  * Stargate Base
    * *Address* - removed (to be regenerated at target spot)
    * *Dialed address* - removed
    * **Milky Way-only:** *Linked DHD* - removed

* _/sgdebug_<br>
This is my helper command. I use it for debugging and I don't want to remove and readd this every single time. Please don't call it.