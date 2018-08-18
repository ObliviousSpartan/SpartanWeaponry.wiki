# API Usage Tutorial

### Knowledge Required
You will need to know how to make a basic mod with Items at the very least.

## Preparation
In order to use the Spartan Weaponry API in your mod, you will need to do the following:
* Have your modding IDE set up. I will not cover this as you should know how to do this already.
* Download the API source from here: [https://github.com/ObliviousSpartan/SpartanWeaponry-API/archive/master.zip](https://github.com/ObliviousSpartan/SpartanWeaponry-API/archive/master.zip)
* Download the current version of the mod from here: [https://minecraft.curseforge.com/projects/spartan-weaponry](https://minecraft.curseforge.com/projects/spartan-weaponry)

NOTE: Currently only version "beta-1.2.0" of Spartan Weaponry supports the API. Any older versions do not!

## Installation
### Step 1
* **(Recommended)** Unzip and place the API in a folder separate to your main source code, in "src/api/java". Using this method means the API class files will not be built into your mod.

![](https://imgur.com/IhUrYG4.png)

* Alternatively, Unzip and place the API either in the java source folder of your mod development environment, in "src/main/java/". This method includes the API in your mod *.jar file when you build it.

![](https://imgur.com/OR0dK93.png)

### Step 2
Place the Spartan Weaponry mod *.jar in your working folder for testing your addon out. Place it in "run/mods".

![](https://imgur.com/stYWdZd.png)

### Step 3 
(For the recommended installation method only. If you are using the alternative installation method, you can safely skip this step)

Now run your IDE of choice (I'll use Eclipse for this tutorial). Now you won't be able to do anything with the API yet because the IDE doesn't know that the API source should be treated as such. All you need to do is right click your main
project, and select "New->Source Folder".

![](https://imgur.com/VD8hFUL.png)

Then under "Folder Name", select "Browse", and select the folder "src/api/java" as your new source.

![](https://imgur.com/nm4NxzI.png)

All done! Now you are ready to use the API in your mod!

## Using the API

Now it's time to use the API to make a weapon from Spartan Weaponry with a custom material.

### Step 1: The ToolMaterialEx

You will need to make a custom tool material to use for weapons. Spartan Weaponry achieves this by making a extended tool material class containing all the data needed for this job. It is now part of the API, so we can make our own.

The extended tool material class is required because it allows Forge OreDictionary support for repairing weapons, as well as making use of a colour tinting function for weapon models (more on that later).

To make your own extended tool material, all you need to do is instantiate the material somewhere in your mod. It is recommended to place it in the class where you initialize your items. For example:

    public static ToolMaterialEx materialEnderium = new ToolMaterialEx("enderium", "ingotEnderium", Reference.ModID, 0x0F6363, 0x107272, 4, 2048, 7.5f, 8.0f, 18);

The first argument here is the name of the material, in a  `String`. This is used to find localization keys for the material.

The second argument is the OreDictionary entry for the material required to repair the weapons, in a `String`.

The third argument is simply the addon mod's Mod ID, in a `String`.

The fourth and fifth arguments are `int` arguments for when you use the API's colour tinting system for your weapon Item Models. They are displayed in hexadecimal here for simple colour picking using an Image Editor of your choice.

![](https://imgur.com/XwFrGKy.png)

If you don't want to use the colour tinting system, you can simply set both these to 0.

The last five arguments will be familiar if you have made custom vanilla tool materials before. They affect the harvest level, durability, efficiency, base damage, and enchantability respectively.

Once you've done this, you will need to add language localization keys so Spartan Weaponry knows what names to look for your material. e.g. in 'en_us.lang':

    material.spartanweaponryaddontest:enderium=Enderium
    material.spartanweaponryaddontest:ingotEnderium=Enderium Ingot

Replace "spartanweaponryaddontest" with your mod's Mod ID, and replace "enderium" with your material name, as well as "ingotEnderium" with the OreDictionary entry specified in your material.

### Step 2 Creating a weapon
(Coming soon)