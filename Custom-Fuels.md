> ## Fuel Parameter
Fuel has 3 required and 1 optional parameter. When adding a new fuel, you'll have to set at least the 2 required parameter.
### Required
- nbt
- burn duration
- heat strength

_nbt_ determines whether you want the items nbt to be considered or not (true/false)
_burn duration_ determines the duration the fuel is supposed to burn. It is set in ticks (20 ticks = 1 second)
_heat strength_ determines the heat increase speed and a leads to a dynamic max heat. It is a fictional value of the mod that you need to develop a feeling for (by testing)

### Optional
- max heat

while _max heat_ is already determined dynamically based on your _heat strength_, you might prefer having more control over it by hard binding it to a specific temperature. But use that with caution. If the set max heat is too far from the dynamically created heat, it may cause awkward temperature jumps.


## Add Fuel (command)
Your most common way to add fuel is via command. You simply have to hold the item/fuel in your hand and type the following command:

`/realistic_furnace fuel add [considerNbt] [burnDuration] [heatStrength] ([maxHeat])`

Example commands:

`/realistic_furnace fuel add false 1600 0.9` (default parameter for coal)
`/realistic_furnace fuel add false 150 0.1 800` (default parameter for sticks)

## Add Fuel (config)
the fuels have their own config you can find by following `~/config/realistic_furnace/fuels.json`.
The only advantage you have by adding fuels there is that you can add tags (item groups) there too. You can already find an example for *planks in the .json:

`
{
    "item": "#minecraft:planks",
    "burnTime": 300,
    "heatStrength": 0.1,
    "maxHeat": 800,
    "nbt": ""
  }
`

## Remove Fuel (custom)
To remove a custom fuel all you need is the items id to run the following command:

`/realistic_furnace fuel remove minecraft:lava_bucket`

_Note: You can see the items id by pressing F3 + H and then hover over the item_

But this command has a little downside. If you have multiple nbt entries for a single item and then want to remove only one of these, you'll end up removing all fuel entries with this command since they share the same item id. To avoid that you can navigate to the fuels.json manually (`~/config/realistic_furnace/fuels.json`) and remove the desired entry by hand.

## Edit/Remove Fuel (default)
To edit or remove a default fuel 