ULTRAKIT provides an API to load and modify custom weapons, as well as extensions that can be useful in any project. This page aims to document the features provided for easy reference.
# Base Unity Functions
While this guide will not provide an extensive list of Unity's functions, which can be found [here](https://docs.unity3d.com/2019.4/Documentation/ScriptReference/index.html), it will provide some important ones to creating any Monobehaviour script.
* `Start()` is called when the script is enabled on the frame before the first `Update()` cycle.
* `Awake()` is called when the script is first initialized, even if disabled.
* `Update()` is called every frame.
* `FixedUpdate()` is called on the frequency of the physics system, making it framerate independent. By default, this is every 0.02 seconds.
* `LateUpdate()` is called every frame after `Update()`.
* `OnEnable()` is called when the script is enabled and active.
* `OnDisable()` is called when the script is disabled or its game object is destroyed.
# Weapon Loader
The Weapon loader is located under the namespace `ULTRAKIT.Loader`. It provides the means to register and modify weapons.
#### `LoadWeapons(AssetBundle bundle)`
This method loads all Weapon objects contained inside the provided AssetBundle. It also loads built-in persistent weapon data: equipped variants, loadout order, and unlocked status.

The method returns an array of all loaded weapons.
#### `idToWeapon(string bundleName, string weaponId)`
This method searches the internal registry for a weapon with the id `weaponId` under the key `bundleName`, returning it on a success. Otherwise, it returns `null`.
#### `SetWeaponUnlock(string bundleName, string weaponId, bool state)` or `SetWeaponUnlock(Weapon weapon, bool state)`
This method either locks or unlocks a weapon from the player and terminal, returning `true` on a success.

# Extensions
ULTRAKIT provides a number of object extensions and standalone utility methods.
## Asset Loader
#### `LoadAsset(string filePath, string name)`
Loads and returns an asset of `name` from an asset bundle at path `filePath`.
#### `LoadAllAssets(string filePath)`
Loads and returns all assets in an asset bundle at path `filePath`.
#### `LoadAssets(string filePath, string[] names)`
Loads and returns assets with names `names` in an asset bundle at path `filePath`.
#### `LoadAssetAsync(string filePath, string name)`
Returns an AssetBundleRequest for asset of name `name` in an asset bundle at path `filePath`.
#### `LoadAllAssetsAsync(string filePath)`
Returns an AssetBundleRequest for all assets in an asset bundle at path `filePath`.
#### `LoadAssetsAsync(string filePath, string[] names)`
Returns an array of AssetBundleRequests for assets with names `names` in an asset bundle at path `filePath`.
#### `GetAll<T>(object[] allAssets)`
Returns all objects in the array `allAssets` whose type match T.
## Reflection Extensions
####