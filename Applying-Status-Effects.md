This guide will walk us through extending ability to be able to apply a status effect.

### 1. Effect Placement
First we need to figure out where we're going to call the effect. In our case, we're gonna call it once the projectile hits the target, right after dealing damage.
We will call `ApplyStatus()` from the target's [StatusManager](StatusManager) component and pass in the newly instanced effect.
```c#
p.onTargetReached += () =>
{
	target.GetComponent<StatManager>().TakeDamage(5, this);
	
        target.GetComponent<StatusManager>().ApplyStatus(new DoT()
	{
		target = target.GetComponent<StatManager>(),
		tickDmg = 1,
		duration = 3,
		sourceAbility = this
	});

	FinishAbility();
};
```

### 2. Creating the Effect
We will create the effect by instancing a class of that effect and passing in all the data needed.
```c#
new DoT()
{
	target = target.GetComponent<StatManager>(),
	tickDmg = 1,
	duration = 3,
	sourceAbility = this
});
```
