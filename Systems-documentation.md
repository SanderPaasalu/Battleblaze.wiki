Documentation about the various back-end systems in the game. Intended to help give a better understanding of the code and how it all works together.


# Player stats
> Rome wasn't built in a day - Sun Tzu

*This system is currently heavily work in progress*

Handles the tracking and changing of the player's inherent stats (health, shields, attack power and movement speed).

## General
#### Core classes
- CharacterStat
- StatModifier

## Usage
*This is where how you'd put how someone could use the system if they wanted to add health to the player, for example.*

## Code



<!----------->
<!--- StatModifier --->
<!----------->

<details><summary>StatModifier</summary>
   
   1. **Values**
```c#
public readonly float Value;
public readonly StatModType Type;
public readonly int Order;
```
*NB: Uppercase value names*

   2. **Constructor**
```c#
StatModifier(float value, StatModType type, int order)
```

`value` Describes how much the stat will be modified. ***Required***

`type` A custom enum (located in the same file) which tells the class if it's a flat numerical increase (`StatModType.Flat`) or a percentage increase (`StatModType.Percent`). ***Required***

`order` Describes when this specific stat modifier should be calculated. This mainly plays a role when percentages are involved. Defaults to the order in which stat mod types are listed in the enum. ***Optional***
```c#
public enum StatModType
{
    Flat,
    Percent
}
```
**Example**

*\*How to define a StatModifier\**
</details>



<!----------->
<!--- CharacterStat --->
<!----------->

<details><summary>CharacterStat</summary>

   1. **Values**
```
gonna do later, k
```

   2. **Constructor**
```c#
CharacterStat(float baseValue)
```

`baseValue` Describes the base value of the stat. ***Required***

   3. **Functions**
```c#
public void AddModifier(StatModifier mod)
```
Adds a new stat modifier to the list of stat modifiers and sorts them with the sorting function `CompareModifierOrder`.
It also sets `isDirty` to `true`.

```c#
private int CompareModifierOrder(StatModifier a, StatModifier b)
```
Sorting function which sorts modifiers based on their `StatModifier.Order` value. Ordering is necessary to avoid possible mathematical abnormalities, when later calculating the final result.

```c#
public bool RemoveModifier(StatModifier mod)
```
Removes given modifier from the character stat's list of modifiers.
It also sets `isDirty` to `true`.

```c#
private float CalculateFinalValue()
```
Calculates the final value for the character stat. Note that this **only** gets called in the `get` property.

**Example**

*\*How to define a CharactetStat\**
</details>


## Acknowledgements
**Kryzarel** - Creator of the [Character stats in Unity](https://forum.unity.com/threads/tutorial-character-stats-aka-attributes-system.504095/) tutorial