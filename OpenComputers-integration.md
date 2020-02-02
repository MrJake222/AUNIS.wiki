# OpenComputers
> [[images/oc_banner.jpg]]<br>
> *Inception*

**[OpenComputers](https://www.curseforge.com/minecraft/mc-mods/opencomputers)** is a mod about computers(duh). It adds fancy-style, modular screens, PCs, servers and much more.<br><br>
AUNIS is compatible with these computers(as of version 1.5) and provides SGC-style dialing by them.

## Methods
List of methods some tileentites support

### Stargate Base
* `engageSymbol(symbolName:string or symbolIndex:number): table`
<br>Spins the ring to the given symbol and engages/locks it.
<br>`symbolName` is the name of the symbol to be engaged.
<br>**Returns** in order:
<br>`status` if null, failure. Otherwise "stargate_spin".
<br>`stargate_failure_*` name of the failure.
<br>`description` description of the failure.

* `engageGate()` <br>Tries to open the gate.
<br>**Returns** in order:
<br>`gateState` can be one of: [OK, NOT_ENOUGH_POWER, ADDRESS_MALFORMED(could mean that the target gate is busy)]

* `disengageGate()` <br>Tries to close the gate.
<br>**Returns** nothing(success) or in order:
<br>`stargate_failure_*` can be one of: [stargate_failure_wrong_end, stargate_failure_not_open].
<br>`description` description of the failure.
<br>`stargateState` current Stargate state.

## Signals
Some of AUNIS blocks generate signals. Most of methods are aimed to be non-blocking, so you'll need callbacks to be able to properly drive a Stargate for example. Here is the list of blocks and signals they emit.

### Stargate Base
* `stargate_added(address: string, caller: boolean, 7*symbolName: string)`
<br>Emmited when Stargate started to spin after succesful `engageSymbol` call.
<br>`address` is the OpenComputers network address of the Stargate component.
<br>`caller` always false in this case.
<br>`7*symbolName` 7 symbols representing the Gate address in the Stargate network<br>

* `stargate_spin_start(address: string, caller: boolean, symbolCount: number, lock: boolean, symbolName: string)`
<br>Emmited when Stargate started to spin after succesful `engageSymbol` call.
<br>`address` is the OpenComputers network address of the Stargate component.
<br>`caller` true if the event was triggered by the action originated from this computer.
<br>`symbolCount` is the index of chevron to be locked/engaged.
<br>`lock` true if the 7th/8th chevron is locking.
<br>`symbolName` name of the symbol to lock.<br>

* `stargate_spin_chevron_engaged(address: string, caller: boolean, symbolCount: number, lock: boolean, symbolName: string)`
<br>Emmited when Stargate finished engaging/locking the symbol after succesful `engageSymbol` call.
<br>`address` is the OpenComputers network address of the Stargate component.
<br>`caller` true if the event was triggered by the action originated from this computer.
<br>`symbolCount` is the index of chevron to be locked/engaged.
<br>`lock` true if the 7th/8th chevron is locking.
<br>`symbolName` name of the symbol to lock.<br>

* `stargate_dhd_chevron_engaged(address: string, caller: boolean, symbolCount: number, lock: boolean, symbolName: string)`
<br>Emmited when a glyph is pressed on a DHD while the computer is attached to the Gate.
<br>`address` is the OpenComputers network address of the Stargate component.
<br>`caller` true if the event was triggered by the action originated from this computer.
<br>`symbolCount` is the index of chevron to be locked/engaged.
<br>`lock` true if the 7th/8th chevron is locking.
<br>`symbolName` name of the symbol to lock.

* `stargate_incoming_wormhole(address: string, caller: boolean, dialedAddressSize: number)`
<br>Emmited when Stargate was dialed from another Gate but hasn't been engaged yet(i.e. BRB not pressed).
<br>`address` is the OpenComputers network address of the Stargate component.
<br>`caller` always false in this case.
<br>`dialedAddressSize` how many symbols dialing site pressed on the DHD(or computer).

* `stargate_open(address: string, caller: boolean, isInitiating: boolean)`
<br>Emmited when Stargate was dialed from another Gate but hasn't been engaged yet(i.e. BRB not pressed).
<br>`address` is the OpenComputers network address of the Stargate component.
<br>`caller` always false in this case.
<br>`isInitiating` if the gate is being opened from this end.

* `stargate_close(address: string, caller: boolean)`
<br>Emmited when Stargate was dialed from another Gate but hasn't been engaged yet(i.e. BRB not pressed).
<br>`address` is the OpenComputers network address of the Stargate component.
<br>`caller` always false in this case.

* `stargate_failed(address: string, caller: boolean)`
<br>Emmited when Stargate fails to open, either on `engageGate` or BRB press.
<br>`address` is the OpenComputers network address of the Stargate component.
<br>`caller` always false in this case.

* `stargate_traveler(address: string, caller: boolean, inbound: boolean, player: boolean)`
<br>Emmited when Stargate receives on transmits matter.
<br>`address` is the OpenComputers network address of the Stargate component.
<br>`caller` always false in this case.
<br>`inbound` the entity is travelling from the other end.
<br>`player` the entity is a player(could be item, animal, minecart, arrow...).

## Simple dialing program
Chech out this [gist](https://gist.github.com/MrJake222/c4f8eab50dd91e8b133a8d51616d7eb7).