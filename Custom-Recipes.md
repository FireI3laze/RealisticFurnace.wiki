In this chapter I will guide you step by step through the progress about how to make custom recipes (including modded items).

This guide assumes you have installed [KubeJS](https://modrinth.com/mod/kubejs).

If you have any questions you are welcome to join my [discord](https://discord.gg/bE7zahUVbt).

## Path Navigation & Basic Layout
After you successfully installed KubeJS and started the client at least once to generate it's folders, you can navigate to the root of your Modpack. This is usually done by navigating to the overview of your project and finding the "open folder" button

Inside your project root you should find a folder named "kubejs". In there you go to "server_scripts". Now you have to create a new .js file. You can name it however you want, let's use realistic_furnace as example - realistic_furnace.js. Then you open that file with either the text editor or your prefered developer environment

Inside that file you can already type:

`ServerEvents.recipes(event => { #code here })`

The code from the following steps is required to be put in between the brackets.

If you modify multiple recipes, make sure you add a comma behind every final closing bracket of a code block except for the last one. Think of it like a list 

Pictures provided for Modrinth and CurseForge

## How to remove a recipe
To remove a recipe, you add some simple code. Let's assume you want to remove the recipe that smelts clay into bricks. Then you type this:

`
event.remove({
    "type": "realistic_furnace:realistic_smelting",
    output: 'minecraft:brick'
  })
`

It works the same with every other item, you just have to change the output value. Let's say you want to remove the recipe for raw iron into iron:

`
event.remove({
    "type": "realistic_furnace:realistic_smelting",
    output: 'minecraft:iron_ingot'
  })
`

_You can see the ID of the items if you press ingame F3 + H to enable advanced tooltips and then hover over the item_

## How to add a recipe
Assuming you want to add a recipe that allows you to smelt a Block of Raw Iron to an Iron Block, it would have to look like this:

`
event.custom({
    "type": "realistic_furnace:realistic_smelting",
    "ingredients": [
      { "item": "minecraft:raw_iron_block" }
    ],
    "output": { "item": "minecraft:iron_block" },
    "requiredHeat": 1300
  })
`

The number of requiredHeat sets the heat that is required to successfully smelt the item **in Celsius**, regardless of your individual configuration settings. Keep in mind that the current max heat the furnace can achieve and handle is 1650°C. From there on, it has an increasing chance to explode

A second example for gold with a melting point at 1000°C:

`
event.custom({
    "type": "realistic_furnace:realistic_smelting",
    "ingredients": [
      { "item": "minecraft:raw_gold_block" }
    ],
    "output": { "item": "minecraft:gold_block" },
    "requiredHeat": 1000
  })
`

You can also edit the output amount. E.g. if you want 2 Gold Blocks instead of 1 as output, you simply have to add a count:

`
event.custom({
    "type": "realistic_furnace:realistic_smelting",
    "ingredients": [
      { "item": "minecraft:raw_gold_block" }
    ],
    "output": { "item": "minecraft:gold_block", count: 2 },
    "requiredHeat": 1000
  })
`

You can see the ID of the items if you press ingame F3 + H to enable advanced tooltips and then hover over the item

## How to edit a recipe
Well, this is fairly straight forward. It combines the two steps above. First you follow the instructions on *2.1 How to remove a recipe* to remove the current recipe and then on *2.2 How to add a recipe*  to add the new version of the recipe with the desired changes

## How to add an overheat product
If no item is set (like in **2.2.**), when you overheat an item by smelting it at a too high temperature, it will just disappear at some point. But instead you can also add an item to what it should be converted to. E.g. if you have Supplementary installed, you can let it turn into ash. But to keep this example Vanilla, I use Gunpowder instead

To achieve that, you do the same like in 2.2 and just add the line "overheatedOutput": { "item": "modid:itemid" },

`
event.custom({
    "type": "realistic_furnace:realistic_smelting",
    "ingredients": [
      { "item": "minecraft:raw_iron_block" }
    ],
    "output": { "item": "minecraft:iron_block" },
    "overheatedOutput": { "item": "minecraft:gunpowder" },
    "requiredHeat": 1300
  })
`

This code adds a new recipe to smelt a Block of Raw Iron to a Block of Iron unless the temperature is too high, then it will turn the Block of Raw Iron into Gunpowder

Note: If you want to add an overheat product to an existing recipe, make sure you remove the existing recipe (2.1) before doing the steps above

## How to change the temperature for the overheat threshold
Just like above, you just have to add an additional parameter ("overheatedHeat") and valid value (the temperature threshold you desire). Not setting that parameter like in the example above will automatically put the overheat threshold at 50% higher than the required heat (e.g. for 1000°C required heat the threshold would be at 1500°C)

The example above with a custom threshold would look like this:

`
event.custom({
    "type": "realistic_furnace:realistic_smelting",
    "ingredients": [
      { "item": "minecraft:raw_iron_block" }
    ],
    "output": { "item": "minecraft:iron_block" },
    "requiredHeat": 1300,
    "overheatedOutput": { "item": "minecraft:gunpowder" },
    "overheatedHeat": 1500
  })
`