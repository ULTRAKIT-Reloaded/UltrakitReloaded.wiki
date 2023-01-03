# Creating a Project
To create a custom spawnable, you must first create a Unity project to create it in.
1. Create a new Unity 2019.4 project.
2. Create a folder called Assemblies in the Assets folder of the project or directly through the assets window.
3. From `[Your ULTRAKILL Directory]\ULTRAKILL_Data\Managed` copy Assembly-CSharp.dll into the folder or drag and drop it into the assets window.
4. From the ULTRAKIT.zip file, copy ULTRAKIT.Data.dll and ULTRAKIT.Editor.dll into the folder or drag and drop them into the assets window.
5. At the top of the assembly info, under the 'General' header, uncheck the box 'Validate References' and hit Apply under 'Platform settings' for Assembly-CSharp.dll and ULTRAKIT.Data.dll.
6. Create another folder that will contain all of the assets used in your addon.
7. Click on this folder and at the bottom right, click the AssetBundle dropdown. Create a new asset bundle for your mod content.
8. Inside the new asset folder, right click and select `ULTRAKIT > Exporter`. This will be used to export your assets into an asset bundle.
The project is now ready to start creating custom spawnables! The asset bundle you create will be loaded by your addon, providing access to any of the assets stored inside. The asset bundle can be passed to ULTRAKIT using `ULTRAKIT.Loader.SpawnerArmLoader.LoadSpawnables(assetBundle)` to register custom spawnables.

***IMPORTANT: Make sure the asset bundle name is unique to prevent conflicts! This will act as the unique key to your assets.***

# Creating a spawnable
To create a custom spawnable, first right click inside your new assets folder and select `ULTRAKIT > New Spawnable`. This creates the UKSpawnable object that ULTRAKIT will load into the game.
### type
The `type` field determines which part of the spawn menu your spawnable will be placed in.
### identifier
The `identifier` field serves as a unique identifier for you spawnable.
### prefab
The `prefab` field contains the actual object you want to spawn.
### icon
The `icon` field contains the sprite that will be displayed in the spawn menu. 128x128 appears to be ideal.

## Creating a Prefab
### Importing the model
Import a model file by copying it into the assets folder or dragging and dropping it into the assets window. In the import settings, under Materials, select "Extract Textures" and "Extract Materials" as needed to import embedded textures/materials. Under Model, you can adjust the scale factor, or adjust it directly on the created object.
### Creating the prefab
Drag the imported model into the object hierarchy to create an object instance, then drag that back into the assets window and select "Create New Variant Prefab". Adjust the default scale, position, and rotation of the spawnable as needed.

## Notes
When using Blender to model, align the object to keep Y+ up, Z+ forward, and apply all transforms. Create an empty at the origin to hold all the hat pieces. Export to .fbx, set Path Mode to "Copy", and select "Embed Textures" righty next to it.

Custom spawnables can be loaded in the same asset bundle as weapons and hats.