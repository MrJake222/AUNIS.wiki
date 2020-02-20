# OpenComputers
> [[images/oc_banner_new.jpg]]<br>
> *Inception*

**[OpenComputers](https://www.curseforge.com/minecraft/mc-mods/opencomputers)** is a mod about computers(duh). It adds fancy-style, modular screens, PCs, servers and much more.<br><br>
AUNIS is compatible with these computers(as of version 1.5) and provides SGC-style dialing by them.


## Simple dialing program
Check out this [gist](https://gist.github.com/MrJake222/c4f8eab50dd91e8b133a8d51616d7eb7).

## Methods
List of methods some **TileEntites** support

### Stargate Base
* `engageSymbol(symbolName:string or symbolIndex:number): table`
Spins the ring to the given symbol and engages/locks it.
<br>**Parameters**:
<br>`symbolName` is the **name** of the **symbol** to be engaged.
<br>`symbolIndex` is the **index** of the **symbol** to be engaged. See [here](https://github.com/MrJake222/AUNIS/blob/master/src/main/java/mrjake/aunis/stargate/EnumSymbol.java).
<br>**Returns**:
<br>`status` If **null**, command failed, otherwise *"stargate_spin"*.
<br>`stargate_failure_*` Name of the failure (**busy**, **full**, **contains**, **not_merged**).
<br>`description` **description** of the failure.

> From *1.8* **don't use** `engageGate` as the gate engages automatically.

* `engageGate()`
Tries to open the gate.
<br>**Returns**:
<br>`status` If **null**, command failed, otherwise *"stargate_engage"*.
<br>`stargate_failure_*` Name of the failure (**busy**, **opening**, **not_merged**).
<br>`description` **description** of the failure.
<br>`gateState` State after the `engageGate` command. (**BUSY** [Source gate], **NOT_ENOUGH_POWER**, **ADDRESS_MALFORMED** [could mean that the target gate is busy]).

* `disengageGate()`
Tries to close the gate.
<br>**Returns**:
<br>`status` If **null**, command failed, otherwise *"stargate_disengage"*.
<br>`stargate_failure_*` can be one of: (**wrong_end**, **not_open**, **not_merged**).
<br>`description` **description** of the failure.

## Signals
Some of AUNIS blocks generate signals. Most of methods are aimed to be **non-blocking**, so you'll need **callbacks** to be able to properly drive a Stargate for example. Here is the list of blocks and signals they emit.

### Universal parameters
All signals received by your computer will have *at least* **2 parameters**:
<br>`address` is the OpenComputers network address of the Stargate component.
<br>`caller` true if the event was triggered by the action originated from this computer.

### Stargate Base
* `stargate_spin_start(address: string, caller: boolean, symbolCount: number, lock: boolean, symbolName: string)`
Emmited when Stargate started to spin after succesful `engageSymbol` call.
<br>**Parameters**:
<br>`symbolCount` is the **index** of **chevron** to be locked/engaged.
<br>`lock` `true` if the 7th/8th chevron is **locking**.
<br>`symbolName` **name** of the **symbol** to lock.<br>

* `stargate_spin_chevron_engaged(address: string, caller: boolean, symbolCount: number, lock: boolean, symbolName: string)`
Emmited when Stargate finished engaging/locking the symbol after succesful `engageSymbol` call.
<br>**Parameters**:
<br>`symbolCount` is the **index** of **chevron** to be locked/engaged.
<br>`lock` `true` if the 7th/8th chevron is **locking**.
<br>`symbolName` **name** of the **symbol** to lock.<br>

* `stargate_dhd_chevron_engaged(address: string, caller: boolean, symbolCount: number, lock: boolean, symbolName: string)`
Emmited when a glyph is pressed on a DHD while the computer is attached to the Gate.
<br>**Parameters**:
<br>`caller` always `false` in this case.
<br>`symbolCount` is the **index** of **chevron** to be locked/engaged.
<br>`lock` `true` if the 7th/8th chevron is **locking**.
<br>`symbolName` **name** of the **symbol** to lock.

* `stargate_incoming_wormhole(address: string, caller: boolean, dialedAddressSize: number)`
Emmited when Stargate was dialed from another Gate but hasn't been engaged yet(i.e. BRB not pressed).
<br>**Parameters**:
<br>`caller` always `false` in this case.
<br>`dialedAddressSize` how many symbols dialing site pressed on the **DHD** (or computer).

* `stargate_open(address: string, caller: boolean, isInitiating: boolean)`
Emmited when Stargate was dialed from another Gate but hasn't been engaged yet(i.e. BRB not pressed).
<br>**Parameters**:
<br>`caller` always `false` in this case.
<br>`isInitiating` if the gate is being opened from this end.

* `stargate_close(address: string, caller: boolean)`
Emmited when Stargate was dialed from another Gate but hasn't been engaged yet(i.e. BRB not pressed).
<br>**Parameters**:
<br>`caller` always `false` in this case.

* `stargate_failed(address: string, caller: boolean)`
<br>**Parameters**:
<br>Emmited when Stargate fails to open, either on `engageGate` or BRB press.
<br>`caller` always `false` in this case.

* `stargate_traveler(address: string, caller: boolean, inbound: boolean, player: boolean)`
<br>**Parameters**:
<br>Emmited when Stargate receives on transmits matter.
<br>`caller` always `false` in this case.
<br>`inbound` the **Entity** is travelling from the other end.
<br>`player` the **Entity** is a **EntityPlayerMP**(could be item, animal, minecart, arrow...).