# Overview
Sleeping bags are blocks that act almost just like vanilla Minecraft beds. You can place them down and right click them at night to go to sleep, waking up at daytime. The only difference is that sleeping bag items are stackable in the inventory, up to 64, and using sleeping bags will not set a new spawn point. The next time you die, you will respawn back at the last bed you slept in (or the world spawn point) like normal.

# Recipe
The recipe for sleeping bags is simply three pieces of matching color wool in a straight line.

![](https://i.imgur.com/XuvhkEw.gif)

You can also dye a regular White Sleeping Bag into any of the other colors!

![](https://i.imgur.com/Swms44J.gif)

# Configuration Options
### Auto Pick-Up Sleeping Bag
Set to true to automatically attempt to pick up the sleeping bag after sleeping. This will remove the sleeping bag block from the world and place it in the next available slot in your inventory. If your inventory is full, the item will spawn in the world for you to pick up.
### Auto-Use Sleeping Bag
Set to true to automatically attempt to use the sleeping bag when selected. This will check for all the usual sleep requirements and also check for space necessary to place the sleeping bag. You can still place the sleeping bag normally by sneak right-clicking instead.
### Insulated Sleeping Bags
This is a Tough as Nails compatibility feature. Set to true to increase player temperature after waking up from sleeping bags. This will only activate if the player temperature is below normal. Every 1000 ticks slept will increase player temperature by 1, up to a maximum increase of 5, up to a maximum total of 10 (normal).