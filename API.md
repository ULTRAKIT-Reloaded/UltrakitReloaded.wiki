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
#### `UnloadWeapons(string bundleName)`
This method removes all weapons from bundle `bundleName` from the registry and unloads the asset bundle.
#### `idToWeapon(string bundleName, string weaponId)`
This method searches the internal registry for a weapon with the id `weaponId` under the key `bundleName`, returning it on a success. Otherwise, it returns `null`.
#### `SetWeaponUnlock(string bundleName, string weaponId, bool state)` or `SetWeaponUnlock(Weapon weapon, bool state)`
This method either locks or unlocks a weapon from the player and terminal, returning `true` on a success.

# Hat Loader
The Hat loader is located under the namespace `ULTRAKIT.Loader`. It provides the means to register and manage hats.
#### `LoadHats(AssetBundle bundle)`
This method loads and registers all Hat objects and HatRegistry objects contained within the provided AssetBundle.
#### `SetAllActive(string hatID, bool active)`
Sets the given hat's active state on all HatsManager instances.

# Buff Loader
The Buff loader is located under the namespace `ULTRAKIT.Loader`. It provides the means to register custom enemy buffs.
#### `RegisterBuff(IBuff buff)`
This method registers a custom buff to the game.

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
Returns all objects in the array `allAssets` whose type match `T`.
## Reflection Extensions
#### `GetPrivate<T>(this object obj, string name)`
Extension on all objects. Returns the value of a private field of name `name`.
#### `SetPrivate(this object obj, string name, object value)`
Extension on all objects. Sets the value of a private field of name `name` to `value`.
## DazeExtensions
#### `GetComponentsInArray<T>(this Component[] source)`
Extension to Component arrays. Returns all Components of type `T` in the objects of the array.
#### `GetAllComponentsInArray<T>(this Component[] source)`
Extension to Component arrays. Returns all Components of type `T` in all objects and children in the array.
#### `ListChildren(this Component parent)`
Extension to any Component. Returns all children of the parent transform.
#### `FindInChildren(this Component parent, string name)`
Extension to any Component. Returns the last found child with name `name`.
#### `PrefabFind(string name)`
Searches through all assets located in 'Resources' folders and returns a prefab of name `name`.
#### `PrefabFind(this AssetBundle bundle, string bundlename, string name)`
Extension to AssetBundle. If provided an AssetBundle, loads asset `name` from it. Otherwise, searches for an AssetBundle `bundlename` in `ULTRAKILL_Data\StreamingAssets` and attempts to load an asset `name`. Returns loaded object on success, otherwise returns an empty GameObject.
#### `LoadFromLoaded(this AssetBundle bundle, string name)`
Extension to AssetBundle. Returns an asset bundle of name `name` from all currently loaded asset bundles on success, otherwise returns `null`.
## PeterExtensions
#### `FindIndexOf<T>(this T[] source, T obj)`
Extension to arrays. Returns the index of the first found object `obj` on success, otherwise returns `0`.
#### `FindIndexesOf<T>(this T[] source, T obj)`
Extension to arrays. Returns the indexes of all instances of object `obj` found on success, otherwise returns an empty array.
#### `GetInternalType(string _input)`
Returns a type protected internally in Assembly-CSharp.
#### `RenderObject(GameObject obj, Layermask layer)`
Reapplies object materials to properly render an instantiated object, because of weird jank.
#### `RemoveRange<T>(this List<T> list, T[] range)` or `RemoveRange<T>(this List<T> list, List<T> range)`
Extension to lists. Removes an array or list of objects from a list, effectively the reverse of `AddRange()`.
#### `ReplaceOrAddTo<T>(this List<T> list, T item, int index) where T : new()`
Extension to lists. Sets an index in the list, padding with new objects if necessary to reach it.
## Object Extensions
### CheatsManager
#### `PrintCheatIDs(this CheatsManager manager)`
Extension to CheatsManager singleton. Outputs all registered cheat IDs to the debug console.
#### `SetCheatState(this CheatsManager manager, string _id, bool _state)`
Extension to CheatsManager singleton. Sets and updates the active state of cheat `_id`. Returns `true` on a success.
#### `CheatsManagerPatch.CheatStateChanged`
Event patched into CheatsManager that is called any time a cheat is enabled or disabled.
### GunSetter
#### `RefreshWeapons(this GunSetter gs)`
Extension to GunSetter singleton. Resets weapons while retaining equipped weapon.
## Object Classes
### Cheat.cs
Provides an initializeable class for interacting with the ICheat interface to create a custom cheat. Alternatively, a custom class can be made using the ICheat interface directly.
### Buff.cs
Provides an initializeable class for interacting with the IBuff interface to create a custom buff. Otherwise inheriting the IBuff interface is currently non-functional. 
### HatsManager.cs
Automatically added to any SeasonalHats instances, providing the ability to manage hats, including vanilla hats.
#### `SetHatActive(string hatID, bool active)`
Enables/disables the specified hat.
### BuffsManager.cs
Automatically added to any EnemyIdentifier instances, providing the ability to manage buffs.
#### `SetBuffState(string id, bool active)`
Enables/disables the specified buff.
## Monobehaviours
### public class RenderFixer : MonoBehaviour
Calls PeterExtensions.RenderObject() on the object it is placed on at Start() using the public field `LayerName`. Set using `[object].AddComponent<RenderFixer>().LayerName = [LayerName];`