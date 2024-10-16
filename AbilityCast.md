# Ability Cast class explanation
This page is dedicated to explain how ability cast class is implemented, what does it do, how to extend it and more.

## Basics
Class in itself is really simple. It is just a basic data container like scriptable object, except we don't create a new asset for it, but set data in the inspector of the script it is referenced from.
It only holds data and doesn't do any processing or calculations- all of that is done in [AbilityController](AbilityController) script.

```c#
[System.Serializable]
public class AbilityCast
{
	public enum CastType { SingleTarget, AdjacentAll, AdjacentRow, Line, Row, All }
	public enum CastTargeting { SelfOnly, Ally, Enemy }
	public enum CastTrigger { OnUse, OnHit, OnAnotherCast, OnAnotherCastTrigger, SelectionOnly }

	public string key;
	public string reference;

	public CastType castType;
	public CastTargeting castTargeting;
	public CastTrigger castTrigger;

	public float delay;
	public float scaling;

	public UnityEvent castAction;


	public EntityBehaviour target;
}
```

## Usage
```c#
public class Ability : MonoBehaviour
{
	public List<AbilityCast> casts;
	...
	...
	...
}
```
Here we can see that the Ability class is referencing it, and it's being drawn in the inspector once the Ability script is put onto a game object (a hero for example).

## Properties
<font color='red'>key</font> - A string that distinguishes casts between one another. Also used for referencing a specific cast by this key.

`reference` - used to reference another casts target by its key. For example, when you want to damage adjacent enemies to the selected target. If this is not empty, input from player will be skipped.

`castType` - Determines what type of effect will this cast provide. The effects are:
* SingleTarget - Cast will affect only the chosen target
* AdjacentAll - Cast will affect all adjacent entities and the target
* AdjacentRow - Cast will affect target and adjacent entities in the same row 
* Line - Cast will affect all entities in the same line
* Row - Cast will affect all entities in the same row
* All - Cast will affect all entities on the team
> [!NOTE]
> note: line - vertical, row - horizontal

`castTargeting` - Determines which entity can be targeted:
* SelfOnly - Only caster can be targeted
* Ally - Only ally can be targeted
* Enemy - Only enemy can be targeted

`castTrigger` - Determines when the cast will be triggered:
* OnUse - when ability is used
* OnHit - when target has been hit
* OnAnotherCast - when a referenced cast has been used
* OnAnotherCastTrigger - when a referenced cast has been triggered
* SelectionOnly - the cast is skipped once the ability is used. This is only used for setting up the ability. i.e choosing a main target. This also disables most of other features such as `delay` or `scaling`.

`delay` - puts a delay to the cast trigger. For example if trigger is OnHit and delay is 1s, this cast will be triggered 1 second after a target has been hit. Can be used for example, for a delayed impact explosion. Enemy is hit by a dark matter projectile, after a second of charging, a giant energy is released and damages adjacent enemies.

`scalingStat` - _(not implemented yet)_ Which stat will be used for scaling.

`scaling` - How much of the stat will be used, in percents.

`castAction` - Effect of the cast. i.e spawn vfx, damage enemy, play animation, etc.

`target` - Target chosen for this cast. Will be automatically set if `reference` field is not empty.



