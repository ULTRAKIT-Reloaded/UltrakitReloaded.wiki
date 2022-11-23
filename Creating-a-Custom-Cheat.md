# Creating a new cheat
There are two ways to create a custom cheat, one using ULTRAKIT and the other using a direct inheritance of the ICheat interface.
## 1. Initialize a new `Cheat` class using ULTRAKIT
1. In a new static class, initialize a new `Cheat` class using `public static Cheat [cheatName] = new Cheat()`.
2. Create three static methods: one for when the cheat is enabled, one for when the cheat is disabled, and one for every frame the cheat is active.
3. Assign values to the fields of the `Cheat` class either individually or when initializing the cheat using `new Cheat { [field values] }`.
Cheats created using this method will automatically track the last enabled instance of the cheat.

## 2. Directly inherit ICheat
1. Create a new public class inheriting ICheat using the convention `[ClassName] : ICheat`.
2. Ensure the class has all the same fields as the provided `Cheat` class, replacing the Action fields with the methods `Enable()`, `Disable()`, and `Update()`.
3. Set the field values.

# Registering a new cheat
Register a new cheat using `CheatsManager.Instance.RegisterCheat(ICheat cheat, string category)`.
