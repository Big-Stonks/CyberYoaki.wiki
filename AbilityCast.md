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
	public enum CastTrigger { OnUse, OnHit, OnAnotherCast, OnReferenceEffect }

	public string key;
	public string reference;

	public CastType castType;
	public CastTargeting castTargeting;
	public CastTrigger castTrigger;

	public float delay;
	public float scaling;

	public string animationState;

	public UnityEvent abilityAction;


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
`key` - A string that distinguishes casts between one another. Also used for referencing a specific cast by this key.

`reference` - use this to reference another casts target by its key. For example, when you want to damage adjacent enemies to the selected target. If this is not null, input from player will be skipped.

`castType` - This determines what type of effect will this cast provide. The effects are:
* SingleTarget - Cast will affect only the chosen target
* AdjacentAll - Cast will affect all adjacent entities and the target
* AdjacentRow - Cast will affect target and adjacent entities in the same row 
* Line - Cast will affect all entities in the same line
* Row - Cast will affect all entities in the same row
* All - Cast will affect all entities on the team
* note: line - vertical, row - horizontal











