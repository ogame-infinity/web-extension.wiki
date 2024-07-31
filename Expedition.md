## Introduction

Infinity add a quick launch button for expedition on [`Fleet 1` page](#), allowing you with a single click or the [`e` Shortkeys](https://github.com/ogame-infinity/web-extension/wiki/Shortkeys) to set as target your current X:XXX:16 position, selecting the required ships for your settings, taking into account your bonus, class, Life Forms, and points of the current top 1 player of your universe (may have up to 24h delay).

We try by design to maximize the loot you can have with expedition, a pathfinder will always be added if available (or the best military ship to unlock them), the required amount of cargo for the big metal discovery, the minimal *fleet value* ("PE") to unlock the full loot table, and the best military ship you have to unlock the most ship type for fleet discovery.

![image](https://github.com/ogame-infinity/web-extension/assets/6142277/03fa5f9f-df23-47e2-8944-4fa7a89bd81b)


## Expedition selector 

The pop-up provide various setting: 

1) Combat ship selector (to use if `4) Add Combat ship switch` is enable)
2) Cargo ship selector (Small or Large Cargo)
3) Add Espionage Probe switch
4) Add Combat ship switch
5) [Rotation](#rotation-for-expedition) switch
6) [Standard fleet](#standard-fleet-for-expedition) switch

![Expedition selector ](https://github.com/ogame-infinity/web-extension/assets/6142277/e6d4015d-5ec4-4e22-82fe-1ca80539c9da)

## Advanced settings 

You can customize even further the default behaviour with [OGi settings](#):
1) Chose the default duration of your expedition (should probably be keep at `1` hour as "late" event delay is strongly linked on this)
2) Targeted cargo capacity, will ask OGi to set the number of cargo as to be able to bring back a share of your biggest metal discovery (100% default, could be set at 50% for the big crystal or 1% to aim at the lowest required number of ship per expedition)
3) [Rotation](#rotation-for-expedition) setting set the number of expedition per solar system to launch when the [Rotation switch](#expedition-selector) is enable.

![Advanced settings](https://github.com/ogame-infinity/web-extension/assets/6142277/06592405-f73b-44fb-8a37-708abdc9747c)


## Rotation for expedition 

Rotation feature allow you to send a [fixed number of expedition](#advanced-settings) from multiple planet/moon, as a way to prevent [the dry-out of the p16](#depletion-indicator) that will happen if you send too much expedition to the same solar system.

When the [Rotation switch](#expedition-selector) is enable, OGi will jump to the next planet or moon of your list (in another solar system) and send the next set number of expedition from here: for a number of `1` in rotation, on a 6 expeditions slots / 6 planets (in different solar system), you'll have 1 expedition per planet.

This mean you'll have to provide enough cargo on each position, and be aware of the supply chain on those positions.

Here is how a rotation of 2 on a 14 slots account look like: 

![Rotation for expedition](https://github.com/ogame-infinity/web-extension/assets/6142277/9568d2a6-2f57-4573-a622-c9a70efa145e)

## Size indicator

Expedition may come in 3 size, and you can identify each by their colour:

![Size indicator](https://github.com/user-attachments/assets/75abc59d-a4de-4518-8762-531371d84c99)


## Depletion indicator

Position 16 of solar system have a "depletion" value, with a max and a fixed refilling rate. This enable the game to split the quality and/or (we don't know) quantity of loot table in 4 levels, with the "full" part providing the best rentability for you.

To help you quickly determine the status of your P16, we provide a simple colour coding system:

![Depletion indicator](https://github.com/user-attachments/assets/a724881b-b4f5-4a26-b011-fa6b4faf6c93)



## Standard fleet for expedition 

You can use your own fleet with the paid feature "Officers - Commander".

When the [Standard fleet switch](#expedition-selector) is enable and you've set a standard fleet as the expedition template, OGi will try to use it, or it'll fallback to the internal "best fleet" if  some of the required ship are missing.

Careful with this feature, as you can use sub-optimal composition and bypass OGi minimal *fleet value*.

![Standard fleet for expedition](https://github.com/ogame-infinity/web-extension/assets/6142277/481ed4d6-65c3-4304-b03e-30abda2bd78f)
