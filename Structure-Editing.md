## **Warning: although everything here should work in theory, it is as of yet mostly untested. Please report any issues you have with the system!**

Thaumic Augmentation structures (currently, just the Spire) all use structure files under the hood for their generation and creation. As a result, they take the form of standard resources - meaning they can be overridden and added to.

## Editing an Existing Template
To completely replace an existing piece, you need to place the overriding file into the "data" folder in the **world** directory (due to 1.12 lacking data packs). As an example, to replace the "base_0.nbt" spire piece, put the new NBT file in "<world name>/data/thaumicaugmentation/structures/spire/base_0.nbt".

## Adding a New Template
You may have noticed that there are incrementing numbers after some piece names, and even if there is a single piece, it still has a "0" at the end. This was done intentionally to allow adding extra pieces to the pool of generatable pieces.

To do this, add a new NBT file with the same name but an ending number 1 higher than the previous (remembering that the counting starts at 0). As an example, to add an extra variant of the spire base, your file would be named "base_1.nbt" and placed in the same directory structure as if overriding. Since the outside stairs already have 4 variants, adding another would mean the file would be called "stairs_4.nbt", with the next being "stairs_5.nbt", and so on.

The game will check consecutive numbers of all structure piece names, and add all of them to the list of pieces to choose from. There **cannot** be any skips in the numbers, or the game will stop processing them at the skip. For example, if there is a "base_1.nbt", "base_3.nbt", and "base_4.nbt", only "base_1.nbt" will be loaded, since "base_2.nbt" was skipped.