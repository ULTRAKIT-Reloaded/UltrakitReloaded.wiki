# Creating a Project
To create a custom hat, you must first create a Unity project to create it in.
1. Create a new Unity 2019.4 project.
2. Create a folder called Assemblies in the Assets folder of the project or directly through the assets window.
3. From `[Your ULTRAKILL Directory]\ULTRAKILL_Data\Managed` copy Assembly-CSharp.dll into the folder or drag and drop it into the assets window.
4. From the ULTRAKIT.zip file, copy ULTRAKIT.Data.dll and ULTRAKIT.Editor.dll into the folder or drag and drop them into the assets window.
5. At the top of the assembly info, under the 'General' header, uncheck the box 'Validate References' and hit Apply under 'Platform settings' for Assembly-CSharp.dll and ULTRAKIT.Data.dll.
6. Create another folder that will contain all of the assets used in your addon.
7. Click on this folder and at the bottom right, click the AssetBundle dropdown. Create a new asset bundle for your mod content.
8. Inside the new asset folder, right click and select `ULTRAKIT > New_AssetBundle_Data`. This will be used to export your assets into an asset bundle.
The project is now ready to start creating custom hats! The asset bundle you create will be loaded by your addon, providing access to any of the assets stored inside. The asset bundle can be passed to ULTRAKIT using `ULTRAKIT.Loader.HatLoader.LoadHats(assetBundle)` to register custom hats.

***IMPORTANT: Make sure the asset bundle name is unique to prevent conflicts! This will act as the unique key to your assets.***

# Creating a hat
To create a custom hat, first right click inside your new assets folder and select `ULTRAKIT > New_Hat_Registry`. This creates the HatRegistry object that ULTRAKIT will load into the game, containing all of your Hat objects.
### hatID
The `hatID` field provides a unique identifier for your hat that will be used to manage your hat. Make sure this field is unique to avoid conflicts; package naming conventions are suggested.
### hats
The `hats` field is where you drop all of your Hat objects to register them. Enemy types can safely be skipped. V1's Clash Mode uses the hat assigned to V2.

Next, right click inside your new assets folder and select `ULTRAKIT > New_Hat`. This creates a Hat object.
### obj
The `obj` field is where you will drop the prefab of your hat model. Adjust the transform in the prefab to apply it uniformly across all enemy types.
### position_offset
The `position_offset` field allows you to adjust a position offset off the base model for a specific enemy type.
### rotation_offset
The `rotation_offset` field allows you to adjust a rotation offset off the base model for a specific enemy type.
### scale_offset
The `scale_offset` field allows you to adjust a scale offset off the base model for a specific enemy type.
### enemyType
The `enemyType` field determines which enemy type this Hat object is assigned to.

#### Tip: Use UnityExplorer to adjust the hat in-game on a specific enemy to determine the offsets quickly and easily.

## Creating a Prefab
### Importing the model
Import a model file by copying it into the assets folder or dragging and dropping it into the assets window. In the import settings, under Materials, select "Extract Textures" and "Extract Materials" as needed to import embedded textures/materials. Under Model, you can adjust the scale factor, or adjust it directly on the created object.
### Creating the prefab
Drag the imported model into the object hierarchy to create an object instance, then drag that back into the assets window and select "Create New Variant Prefab". Adjust the default scale, position, and rotation of the hat as needed.

Drag the prefab into the `obj` field of the Hat object to create the first variant.
#### Tip: Use Ctrl+D to duplicate the first Hat object after loading in the model prefab.
***Hats do not light properly, so make sure to set your materials to `Unlit`***

## Notes
When using Blender to model, align the object to keep Y+ up, Z+ forward, and apply all transforms. Create an empty at the origin to hold all the hat pieces. Export to .fbx, set Path Mode to "Copy", and select "Embed Textures" righty next to it.

If making custom weapons as well, hats can be loaded using the same asset bundle.