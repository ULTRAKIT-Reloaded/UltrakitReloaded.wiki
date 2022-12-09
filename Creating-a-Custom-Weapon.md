# Creating a Project
To create a custom weapon, you must first create a Unity project to create it in.
1. Create a new Unity 2019.4 project.
2. Create a folder called Assemblies in the Assets folder of the project or directly through the assets window.
3. From the ULTRAKIT.zip file, copy ULTRAKIT.Data.dll and ULTRAKIT.Editor.dll into the folder or drag and drop them into the assets window.
4. At the top of the assembly info, under the 'General' header, uncheck the box 'Validate References' and hit Apply under 'Platform settings' for ULTRAKIT.Data.dll. You may get an error along the lines of `Unloading broken assembly`. This is caused by the UKPlugin class not being present in the project and will not cause any problems loading the mod. Unchecking `Auto Reference` will remove the error.
5. Create another folder that will contain all of the assets used in your addon.
6. Click on this folder and at the bottom right, click the AssetBundle dropdown. Create a new asset bundle for your mod content.
7. Inside the new asset folder, right click and select `ULTRAKIT > New_AssetBundle_Data`. This will be used to export your assets into an asset bundle.
The project is now ready to start creating custom weapons! The asset bundle you create will be loaded by your addon, providing access to any of the assets stored inside. The asset bundle can be passed to ULTRAKIT using `ULTRAKIT.Loader.WeaponLoader.LoadWeapons(assetBundle)` to register custom weapons.

***IMPORTANT: Make sure the asset bundle name is unique to prevent conflicts! This will act as the unique key to your assets.***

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
### Unlocked
The `Unlocked` field is enabled by default. If disabled, the weapon will not be equipped nor will it appear in the terminal until it has been unlocked using the function `WeaponLoader.SetWeaponUnlock(bundleName, weaponId, unlockState)`.

# Creating a Variant Prefab
## Setting up the Camera
To preview how the variant will look in-game, set the Main Camera's position to `0, 0, 0`, change the FOV Axis to vertical, and change the FOV to 90. Make sure the game view is set to the same aspect ratio as your monitor (typically 16:9).

Preview the weapon using the 'Game' view.
## Creating the Prefab
1. In the Unity Hierarchy, right click and select `Create Empty`. Make sure the object is positioned at `0, 0, 0`. This will serve as the base of the weapon; make sure you give it an appropriate name.
2. Add your weapon model to the Empty game object and position it until you are satisfied. You can add as many object to the weapon as you wish, as long as they connect back to the root Empty.
3. Disable any colliders on the model.
4. When your variant is complete, drag the Empty object into the asset window to create a prefab. Drag this variant into a variant slot on the weapon to add it to your weapon.
Your variant is now created! Repeat for each variant you make, dropping them into the appropriate slots on the weapon. Additionally, if you want any part of your variant to glow, place a `Glow` script on that part and adjust the values to your preference.

### Adding code to your weapon
Having a weapon doesn't mean much if it doesn't do anything. To add code to your weapon, you must first write a script in your own addon that will be placed onto the weapon.
1. Reference Assembly-CSharp.dll in `[Your ULTRAKILL Directory]\ULTRAKILL_Data\Managed` in your project if you haven't already.
2. Reference Unity .dlls as needed in `[Your Unity Install Directory]\2019.4.XXf1\Editor\Data\Managed` and the subfolder `UnityEngine`.
3. Create a new class inheriting `Monobehaviour` and write the code your weapon will be using.
4. Build your addon project and copy the created .dll file into the Assemblies folder you created previously.
5. At the top of the assembly info, under the 'General' header, uncheck the box 'Validate References' and hit Apply under 'Platform settings' so Unity will load your assembly. If your script is valid, it will appear under `Scripts > [Your Assembly Name]` when you click 'Add Component' on a game object, or when you search for the script's name.
6. Add your script to the variant prefab! It will work on any object, although placing it directly on the Empty can help with organization.
Your weapon now has code! As long as both ULTRAKIT and your addon are loaded in UMM, your weapon will run the script when equipped.

## Notes
Prefabs created in this asset bundle can still be accessed in your own code even if they aren't a weapon loaded through ULTRAKIT. This means you could use it to instantiate persistent objects, projectiles, or anything else!

To make your weapon affected by freshness decay, make sure any projectile or explosion created stores the current variant as a `sourceWeapon` passed to the enemy identifier's `DeliverDamage()` function, or manually call `StyleHUD.Instance.AddPoints()` with it.

***For a reference, a basic mod, asset bundle, and unity asset folder are available at https://github.com/PetersonE1/UltrakitTestMod***