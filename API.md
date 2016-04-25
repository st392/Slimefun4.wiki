***

## Basics - Setting up your Build Path.

In order to access Slimefun's API in your Plugin, you will have to add the following dependencies to your Project:
* Bukkit/CraftBukkit/Spigot/etc... 1.9+ ([Latest](https://hub.spigotmc.org/jenkins/job/BuildTools/))
* CS-CoreLib ([Latest](http://dev.bukkit.org/bukkit-plugins/cs-corelib/files/))
* Slimefun ([Latest](http://dev.bukkit.org/bukkit-plugins/slimefun/files/))

To add a .jar File to your Build Path on Eclipse, go to your Project in the Package Explorer, right click it and select "Properties" then go to the Build Path Tab and click "Add external JARs" and select the above mentioned Files.

In addition to that, go to your _plugin.yml_ and add the following line:
>depend: [CS-CoreLib, Slimefun]

***

## Level 1: Creating your own Item

Slimefun allows you to register Items in the Slimefun Guide with very few lines of code.
But before you start creating your Item, you will have to create a Category (unless you want to use one of the built-in Categories).
To do that use one of the following Constructors:

`new Category(ItemStack item)`
>This will create a Category with that ItemStack as it's Item.
>
>Example:
>new Category(new CustomItem(new MaterialData(Material.DIAMOND), "&bDiamond Category", "", "&a> Click to open");
