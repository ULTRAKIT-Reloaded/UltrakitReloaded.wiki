# Creating a new buff
To create a new buff, use the Buff class from ULTRAKIT. The IBuff interface is currently nonfunctional to external projects.
1. In a new static class, initialize a new `Buff` class using `public static Buff [buffName] = new Buff()`.
2. Create three static methods: one for when the buff is enabled, one for when the buff is disabled, and one for every frame the buff is active.
3. Assign values to the fields of the `Buff` class either individually or when initializing the buff using `new Buff { [field values] }`.

# Registering a new cheat
Register a new buff using `BuffLoader.RegisterBuff(IBuff buff)`.

### ***Tip: To access an enemy instance, use `buff.eid` in your static methods.***