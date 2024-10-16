# Ability Cast class explanation
This page is dedicated to explain how ability cast class is implemented, what does it do, how to extend it and more.

### Table of content
* [Basics](#basics)
* [Usage](#usage)
* [Properties](#properties)

## Basics
Class in itself is really simple. It is just a basic data container like scriptable object, except we don't create a new asset for it, but set data in the inspector of the script it is referenced from.
It only holds data and doesn't do any processing or calculations- all of that is done in [AbilityController](AbilityController) script.

```c#
[System.Serializable]
public class AbilityCast
{
	public enum CastType { SingleTarget, AoE, Adjecent, Row, All }
	public enum CastTargeting { SelfOnly, Ally, Enemy }
	public enum CastTrigger { OnUse, OnHit, OnAnotherCast }

	public bool autocast;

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