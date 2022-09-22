# Creating a Project
To create a custom weapon, you must first create a Unity project to create it in.
1. Create a new Unity 2019.4 project.
2. Create a folder called Assemblies in the Assets folder of the project or directly through the assets window.
3. From the ULTRAKIT.zip file, copy ULTRAKIT.Data.dll and ULTRAKIT.Editor.dll into the folder or drag and drop them into the assets window.
4. Create another folder that will contain all of the assets used in your addon.
5. Click on this folder and at the bottom right, click the AssetBundle dropdown. Create a new asset bundle for your mod content.
***IMPORTANT: Make sure the asset bundle name is unique to prevent conflicts! This will act as the unique key to your assets.***
6. Inside the new asset folder, right click and select `ULTRAKIT > New_AssetBundle_Data`. This will be used to export your assets into an asset bundle.
The project is now ready to start creating custom weapons! The asset bundle you create will be loaded by your addon, providing access to any of the assets stored inside. The asset bundle can be passed to ULTRAKIT using `ULTRAKIT.Loader.WeaponLoader.LoadWeapons(assetBundle)` to register custom weapons.

# Creating a weapon
To create a custom weapon, right click inside your new assets folder and select `ULTRAKIT > New_Weapon`. This creates the Weapon object that ULTRAKIT will load into the game.
### id
The `id` field provides a unique identifier for your weapon that will be used to automatically store persistent data and to access it from the registry. This field only needs to be unique to your own mod, other mods will not interfere.
### Names
The `Names` field provides the names of each weapon variant that the player will see in the terminal.
### Variants
The `Variants` field stores the different weapon variants as prefabs. As long as it's a prefab, it will be added to the weapon loadout.
### Alt Variants
The `Alt Variants` field stores alternate versions of the weapon as toggleable alts, like the Slab revolvers. Otherwise, it follows the same rules as normal variants.
### Icons
The `Icons` field stores the sprites that display in the terminal and in the HUD when the weapon is equipped.