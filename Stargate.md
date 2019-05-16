# Stargate

**Stargates** are main structure added by this mod.
They can teleport you, your items and items thrown at it.

## Building
**Stargates** are big multiblock structures that consists of:
* 16 *Stargate Ring Blocks*
* 9 *Stargate Chevron Blocks*
* 1 *Stargate Base Block*

They must be built as shown:
> [[images/stargate_pattern.png]]
> Replace grass block with *Stargate Base Block*

## Merging
When the Stargate is built properly, proper model is being rendered instead of plain blocks. 
> [[images/stargate_merged.png]]
<br>
Now, You'll need to read It's address.

## Stargate addressing system
Stargate address consists of:
* 6 main symbols
* 1 cross-dimension symbol
* Point of origin(dialed on the **DHD**)

To open Stargate's GUI you'll need [Ancient Analyzer](Ancient-Analyzer).
Just right-click on the base block with it.

## GUI
> [[images/stargate_gui.png]]

The GUI consists of two main parts:
* The address part
* The power part

In the first part, the address is shown(duh). Without a **Stargate Glyph Upgrade** you're going to see 6 symbols. If the upgrade was installed it'll show 7 symbols. ***This is required for cross-dimensional travel.*** See [DHD](Dial-Home-Device-(DHD)) page.<br><br>

Make a screenshot of this screen, as you'll need it later to dial that gate. Or sketch it, if you're brave enough.

*Names are here only for reference. They serve no real purpose when dialing.*
> I'm thinking about making an Address Book item where you can store all your addresses. I'm not sure if this kind of rendering is possible with current forge. If it's possible, it will probably be the first feature I'm going to implement in the near-future.

## Operating the gate
Currently, there is only one viable option, The DHD.
> [[images/dhd.png]]

So now, go craft it. Then, place it within 10 block horizontal and 2 block vertical radius around the formed gate's base block(Configurable).

More info on [DHD](Dial-Home-Device-(DHD)) page.
> My far-future plan on this one are integrating OpenComputers support and an old-fashioned way, SGC-style dialing. The slow-spinning ring, chevrons lockin, Walter talkin... Ahh the nostalgy. Someday, my friends, someday.

## Power draw
> [[images/stargate_capacity.png]]
> Giant capacitor, eh?<br>
> Indeed.

There are two ways of powering the Stargate:
* Internal gate buffer
* DHD Control Crystal

The gate itself can hold as much as 15 milion RF. This buffer can be charged by pluging ForgeEnergy-compatible cable at the base block of the Stargate. 

The other method involves DHD and charged control crystal, see [DHD](Dial-Home-Device-(DHD)). The gate will draw power from crystal's buffer. Convenient for off-world gates.

Buffers are selected based of which buffer can handle required amount of energy, but the gate's buffer comes first.

### Maths behind energy draw
> To be reworked<br>

## Upgrades
### Stargate Glyph Upgrade
If you want to be able to make cross-dimensional dials, you'll need some half-ascended O'Neill's magic. Jk you just need **Stargate Glyph Upgrade**. Insert it from the top of the base block on merged gate. Then right-click with the [Ancient Analyzer](Ancient-Analyzer) as usuall.<br><br>

Should look like this:
> [[images/stargate_gui_7.png]]
> *Chevron seven is... engaged?*