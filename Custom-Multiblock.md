In this chapter I will guide you step by step through the process about how to create your own multiblock design.

If you have any questions you are welcome to join my [discord](https://discord.gg/bE7zahUVbt).

## YouTube Tutorial
The video includes and visualizes every step mentioned below except the Modpack Creator Info
https://www.youtube.com/watch?v=6LAJoSPkuG8

## Config File Configuration
*In this step we configure which blocks are considered part of the multiblock. If you are going to use only the blocks that are used in the original furnace, you can skip to 2.*

Before we start you need to know:
You'll have to build the multiblock however you want it to look like in a world (make sure cheats are enabled). Can be creative, doesn't matter. Then you can scan and safe it. But to ensure the scan works properly, you have to tell the mod which blocks should be considered or ignored when scanning. 

You find the config file in: ```~/configs/realistic_furnace/realistic_furnace.toml```

Within there, you can configure the block palette that you are going to use/not use. The config provides you several options like block- and tag whitelists or block blacklists. Assuming you prebuild your multiblock in a flat world, I suggest to blacklist air, grass blocks and dirt. For that, the corresponding line in the config has to look like this: 
```blacklistedBlocks = ["minecraft:air", "minecraft:grass_block", "minecraft:dirt"]```

Feel free to read through the configs for a better understanding

## How to scan a multiblock
In order to scan the multiblock you prebuilt, you have to look at the controller and type the following command:
```/realistic_furnace scan```
As a feedback you'll receive a chat message with all scanned blocks. Take a second to make sure the scanning went through properly
If it says you are missing a valve or have multiple trapdoors, continue with **2.2**, otherwise skip to **2.3**

### Valve?
If you used multiple trapdoors in your build, you'll have to select one as a valve. This is required so the furnace logic and heat control can apply on your custom multiblock. Every furnace needs exactly one valve. If the build contains only one trapdoor, it will be selected automatically as the valve. Without a single trapdoor, you can not continue, because it needs one to control the heat by opening and closing it. So please add at least one

In chat all trapdoors and their position relative to the controller are listed. You can select a trapdoor as valve by typing
```/realistic_furnace registerTrapdoor <x> <y> <z>```
X, Y and Z are not the world coordinates but the coordinates relative to the controller, so those listed in chat

*Hint: You can use a different type of trapdoor to mark the valve as such*
I used for the valve a spruce trapdoor, so the command will look like this:

```/realistic_furnace registerTrapdoor 0 3 1```

In chat you'll receive a confirmation message upon success

## How to save/delete a multiblock
### Save

```/realistic_furnace save [file_name]```

e.g. you want to name the file "my_furnace", you do it like this:

```/realistic_furnace save my_furnace```

*Avoid using spaces or special characters as file name*

### Delete

```/realistic_furnace delete [file_name]```

### Additional Information

If you are in single player, every single block will be saved in a .json file in your modpack instance:

```~/configs/realistic_furnace/multiblock```

If you are playing on a server, it will be stored on the same data path but on the server instead

## How to select a multiblock

When you select a multiblock it will become the new structure that is required to build in order to open the furnace controllers interface and use it. If you are in singleplayer, you can load all multiblock builds you saved in the data path mentioned above. If you are doing it correctly, the game will automatically suggest you the name of all existing files.

To select one you type:

```/realistic_furnace select [file_name].json```

If you named it the same like I did in the example, it will be:

```/realistic_furnace select my_furnace.json```

If you are playing on a server, the process is exactly the same. The only difference is that you don't select a file from your pc but from the server. Once selected, the server will send the new structure design to all players so they see the correct blueprint

*Note: When you select a multiblock it will be selected across every controller in the world*

## Info for Modpack Creator

If you want your multiblock to be the default one for everyone that downloads the modpack for every existing and new created world, you can navigate to the configs and search for this line

```TheFallbackFile = "original_furnace.json"```

Simply replace “original_furnace.json” with the file name you want to set as the default, and that should do the trick. Also, make sure that a file with this name actually exists in the multiblock folder for the client. If you also want to publish a server version, this file must also be present on the server and the config changes need to be done there too