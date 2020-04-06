# Stargate

**Stargates** are main structure added by this mod.
They can teleport you, your items and items thrown at it.
> This page is mainly for Milky Way style gates but some of the information apply globally. This is a subject to change. From 1.6 Orlin gates are available, see [here](Stargate-Orlin).

## Building
**Stargates** are big multiblock structures that consists of(Default small variant):
* 8 *Stargate Ring Blocks*
* 9 *Stargate Chevron Blocks*
* 1 *Stargate Base Block*

They must be built as shown (replace Milky way gate blocks with universe gate blocks):
> [[images/stargate_pattern_new.jpg]]<br>
> As of *1.7*, this is the new default pattern(**Small** and **Medium**). For old one(aka **Large**), see [here](images/stargate_pattern.jpg).

## Merging
When the Stargate is built properly, the proper model is being rendered instead of plain blocks. 
> ![merged universe gate](https://drive.google.com/open?id=1lXuPIoZjCdOqorvaA05s4GOWNi3R4gpq)
<br>
Now, You'll need to read It's address.

## Stargate addressing system
Stargate address consists of:
* 9 main symbols

To open Stargate's GUI just right-click the base block.

## GUI
image outdated
> [[images/stargate_gui.jpg]]
> [Updated image](https://drive.google.com/open?id=1rEMNr-XwbXdGqGJLzwhN47xW2cQgMRJK)

The GUI consists of three main parts:
* The upgrade part
* The address part
* The power part

In the first part. You will see 4 item slots the first item you will need to place in any of these slots is the Milky way Glyphs crystal (you will need this to view and save the address to a notebook page) once you have inserted said crystal into any of the 4 slots you will notice a tab appear on the right-hand side of the GUI when you click on this tab you will be faced with the [Milky way address tab](https://drive.google.com/open?id=1KGZLHPcHH8ufwL3zV_uC72RELFlJAsPt) in this tab there will be an item slot where you can put a notebook page to record the address of this gate. two of the other slots will be used for the other two address types (universe and pegasus) and the last of the 4 slots will, of course, be used for the stargate glyph upgrade.

In the tab or tabs Without a **Stargate Glyph Upgrade** you're going to see 6 symbols. If the upgrade was installed it'll show 8 symbols. ***The first 7 are required for cross-dimensional travel.*** See [DHD](Dial-Home-Device-(DHD)) page.<br><br>

Make a screenshot of this screen, as you'll need it later to dial that gate. Or sketch it, if you're brave enough.
> Or use a **[Notebook Page](Notebook-Page)**

*Names are here only for reference. They serve no real purpose when dialing.*

## Safety precautions
Keep in mind that the *event horizon* and the *unstable vortex* a.k.a *Kawoosh* from 1.6 **kills entities** and **vaporizes blocks**. You can see the range of it by enabling one of the config options in the *Debug* section:<br>
* **Render bounding boxes** - You can see the effect live.
  > [[images/stargate_horizon_killing_live.gif]]
* **Render whole kawoosh bounding box** - Forces the whole Kawoosh killing box to diplay. Also, displays which blocks will be vaporized within the gate.
  >  [[images/stargate_horizon_killing_whole.jpg]]
> This options are client-side

## Operating the gate
Currently, there are two viable options, The [Universe remote](Universe-remote) and the [OpenComputers](OpenComputers-integration) way. Here, we'll discuss the first one.
> 

So now, go find the remote in a ~~[REDACTED]~~.

Universe remote dialing procedure is described on the [Universe remote](Universe-remote) page.

When you finally finish dialing and the horizon stabilizes itself, you will be ready to explore the unknown.

> ![Universe](https://drive.google.com/open?id=1ekQ7xetEzv26YnY2oEFhcXsvwjxwj4k4)<br>
> Kawoosh!

## Camo blocks
> [[images/stargate_camo.jpg]]<br>
> *Camouflage!*

All blocks except Stargate Base can be buried in another block(i.e. they display the other block's model). To do this, you need to right-click with the block held on the block you want to bury.

## Power draw
[energy buffer](https://drive.google.com/open?id=15jpmQFqYQDwrs0JJ_HUh3bVeB3CBmDyJ)

The gate itself can hold as much as 71.28 million RF when fully upgraded with capacitor banks, without upgrades it can only 25% of the max each upgrade adds 25% more storage maxed at 100%. This buffer can be charged by plugging ForgeEnergy-compatible cable at the base block of the Stargate

### Maths behind energy draw
See [here](Power-system).

## Upgrades
### Stargate Glyph Upgrade
If you want to be able to make dials to a milky way gate from a universe gate, you'll need**Stargate Glyph Upgrade and universe code crystal**. Insert them into two of the four upgrade slots in the stargate GUI.
if you want to do the opposite you will need to insert a milky way address crystal and glyph upgrade crystal in two of the four slots in your universe gate and two DHD glyph upgrade crystals into the DHD GUI.

in the milky way gate it should look like this:
> [Milky way gate with Universe address](https://drive.google.com/open?id=1BuCHwALenuqmE2OsixhMxbB_a22TRKbp)

in the universe gate it should look like this:  
> [Universe gate with milky way address](https://drive.google.com/open?id=1j6h8KqqnzaHMjH3GpUkdtLvloY8M7f34)