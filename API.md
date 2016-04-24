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

## Basic Items - Creating your own Item

// TODO