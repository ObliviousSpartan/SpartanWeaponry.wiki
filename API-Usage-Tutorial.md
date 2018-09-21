# API Usage Tutorial

### Knowledge Required
You will need to know how to make a basic mod with Items at the very least.

## Preparation
In order to use the Spartan Weaponry API in your mod, you will need to do the following:
* Have your modding IDE set up. I will not cover this as you should know how to do this already.
* Download the API source from here: [https://github.com/ObliviousSpartan/SpartanWeaponry-API/archive/master.zip](https://github.com/ObliviousSpartan/SpartanWeaponry-API/archive/master.zip)
* Download the latest version of the mod from here: [https://minecraft.curseforge.com/projects/spartan-weaponry](https://minecraft.curseforge.com/projects/spartan-weaponry)

NOTE: Currently only version "beta-1.2.0" and above of Spartan Weaponry supports the API. Any older versions do not!

## Installation
### Step 1
* **(Recommended)** Unzip and place the API in a folder separate to your main source code, in "src/api/java". Using this method means the API class files will not be built into your mod.

![](https://imgur.com/IhUrYG4.png)

* Alternatively, Unzip and place the API either in the java source folder of your mod development environment, in "src/main/java/". This method includes the API in your mod *.jar file when you build it.

![](https://imgur.com/OR0dK93.png)

### Step 2
Place the Spartan Weaponry mod *.jar in your working folder for testing your addon out. Place it in "run/mods".

![](https://imgur.com/stYWdZd.png)

**(Recommended)** Always use the latest version of the API and the mod, since it contains the latest functionality for the API. Check regularly on this GitHub repository and the mod's CurseForge page.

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

    @EventBusSubscriber
    public class YourModItems
    {
        public static ToolMaterialEx materialEnderium = new ToolMaterialEx("enderium", "ingotEnderium", Reference.ModID, 0x0F6363, 0x107272, 4, 2048, 7.5f, 8.0f, 18);
    }

The first argument here is the name of the material, in a  `String`. This is used to find localization keys for the material.

The second argument is the OreDictionary entry for the material required to repair the weapons, in a `String`.

The third argument is simply the addon mod's Mod ID, in a `String`.

The fourth and fifth arguments are `int` arguments for when you use the API's colour tinting system for your weapon Item Models. They are displayed in hexadecimal here for simple colour picking using an Image Editor of your choice. Shown below is GIMP's colour picker. Use the HMTL notation for the hexadecimal version, while adding '0x' in front of it for the colour arguments.

![](https://imgur.com/XwFrGKy.png)

If you don't want to use the colour tinting system, you can simply set both these to 0.

The last five arguments will be familiar if you have made custom vanilla tool materials before. They affect the harvest level, durability, efficiency, base damage, and enchantability respectively.

Once you've done this, you will need to add language localization keys so Spartan Weaponry knows what names to look for your material. e.g. in 'en_us.lang':

    material.spartanweaponryaddontest:enderium=Enderium
    material.spartanweaponryaddontest:ingotEnderium=Enderium Ingot

Replace "spartanweaponryaddontest" with your mod's Mod ID, and replace "enderium" with your material name, as well as "ingotEnderium" with the OreDictionary entry specified in your material.

### Step 2 Creating a weapon
Now, in your item registration class, where items are registered, you can now create a Spartan Weaponry weapon using your custom material! Create a blank item instance there.

    @EventBusSubscriber
    public class YourModItems
    {
        public static ToolMaterialEx materialEnderium = new ToolMaterialEx("enderium", "ingotEnderium", Reference.ModID, 0x0F6363, 0x107272, 4, 2048, 7.5f, 8.0f, 18);
    
        public static Item daggerEnderium = null;
    }

Now, in your item registration event function in the same class, instantiate the weapon using the appropriate functions provided by the Spartan Weaponry API!

    @EventBusSubscriber
    public class YourModItems
    {
        public static ToolMaterialEx materialEnderium = new ToolMaterialEx("enderium", "ingotEnderium", Reference.ModID, 0x0F6363, 0x107272, 4, 2048, 7.5f, 8.0f, 18);
    
        public static Item daggerEnderium = null;

        @SubscribeEvent
        public static void onItemRegisterEvent(RegistryEvent.Register<Item> ev)
        {
            IForgeRegistry<Item> reg = ev.getRegistry();

            daggerEnderium = SpartanWeaponryAPI.createDagger(materialEnderium, Reference.ModID, DamageHelper.getDamage(WeaponType.DAGGER, materialEnderium.getAttackDamage()), CreativeTabsSWAT.Tab_SWAT);
            
            // Null-check to ensure that the weapon is enabled.
            if(daggerEnderium != null)
                reg.register(daggerEnderium);
        }
    }

The first argument is for the `ToolMaterialEx` class that was made earlier.

The second argument is for your mod's Mod ID, in a `String`

The third argument is for the damage of the weapon, in a `float`. In this example, we are using an API function `DamageHelper.getDamage()` to get the appropriate damage for the weapon, passing in the weapon type, and the base damage as arguments.

The fourth argument is which Creative Tab to place the created item.

The fifth argument (not shown; optional) is for adding any new Weapon Properties to the weapon that is specific to that material. This allows the weapon to have custom behaviour.


After all this, you will need to register the item in the same class, then register the item model using the usual methods. You will also need to add your own item model and recipe files, which this tutorial will not cover.

Repeat adding as many weapons as you wish with this method.

**IMPORTANT:** If the weapon type is disabled in the Spartan Weaponry configuration file, this will result in the API returning a null item! Make sure to null-check any created weapons before registering them proper!

### Item Models
If you want to use the colour tinting system provided by the Spartan Weaponry API, feel free to download and use these item models with your weapons: [https://drive.google.com/open?id=1kHxiG4Uc6jffUChlwDSW3n321hgIrgZz](https://drive.google.com/open?id=1kHxiG4Uc6jffUChlwDSW3n321hgIrgZz)

NOTE: If you are renaming these files, make sure to edit the main "longbow_custom.json" and "crossbow_custom.json" files and search for instances of "yourmodid" and replace them with your Mod Id, and point the references to the correct files for the overrides.

### Using the Colour Tinting System
If you wish to use the colour tinting function provided by the Spartan Weaponry API, then call the following method in your item registration event after all the weapons have been registered:

    SpartanWeaponryAPI.registerColourHandler(Item... items)

You can place all the items you need to call the colour tinting system for using just one call. 

This will tell Spartan Weaponry that these items need to use the colour tints provided in the `ToolMaterialEx` class to tint the items.

### Does your addon mod require Spartan Weaponry? Or is it optional?
If Spartan Weaponry is required to run your addon mod altogether, make sure to add this to your dependencies `String` in your `@Mod()` annotation on your main mod file

    dependencies = "required-after:spartanweaponry@[beta 1.2.0,)"

If Spartan Weaponry is an optional dependency for your mod, make sure to encase any item registration calls in the following:

    if(Loader.isLoaded("spartanweaponry")

That includes the ToolMaterialEx declaration, which you will need to move in to the item registration event.
Also you will need to add this dependency as well:

    dependencies = "after:spartanweaponry@[beta 1.2.0,)"

### Conclusion
That should be all you need to do to begin creating Spartan Weaponry weapons using your own materials! Have fun!