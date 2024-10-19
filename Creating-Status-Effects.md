This guide will walk us through creating a new status effect whether it's a general use effect or a ability specific one.

## 1. Class Location
First, we need to find a place where to create a class. Ultimately, it doesn't matter where the class is created, but we like to be organized so there are two options:
1. For all the general effects that can be reused- we create a new class in the [StatusEffect](StatusEffect) script.
```c#
public class StatusEffect
{
	public int duration;
	public StatManager target;
	public Ability sourceAbility;

	public virtual void OnApply() { }
	public virtual void OnTick() { }
	public virtual void OnRemove() { }
}

public class DoT : StatusEffect, IDamageSource
{
        // ...
}

public class Vulnerable : StatusEffect
{
        // ...
}

public class SomeOtherEffect : StatusEffect
{
        // ...
}
```
2. For all the ability unique effects, we can create those in the class above, or directly in the ability class.
```c#
public class BasicAbility_Fireball : BasicAbility, IDamageSource
{
	protected override IEnumerator AbilitySetup()
	{
                // ...
	}

	protected override IEnumerator PlayOutAbility()
	{
                // ...
	}

	protected override IEnumerator CompleteAbility()
	{
                // ...
	}

        // Right Here v v v
	public class FireMark : StatusEffect, IStatusConsumable, IDamageSource
	{
                // ...
	}
}

```

## 2. Creating the Effect
To create the effect, create a new class and extend it from [StatusEffect](StatusEffect) class.
```c#
public class DoT : StatusEffect, IDamageSource
```
> [!NOTE]
> Again, if the status is going to deal damage, it needs to inherit [IDamageSource](IDamageSource) as well.

## 3. Functionality
There are 3 main functions to override when creating the ability: `OnApply()`, `OnTick()` and `OnRemove()`. In our case, we will override `OnTick()` and tell it to deal damage to the target. We're also going to create a new variable to control the damage so we can adjust it through different abilities.
```c#
public int tickDmg;

public override void OnTick()
{
	target.TakeDamage(tickDmg, this);
}
```
### 3.1 Specifics
In order to understand a logic behind creating abilities, we're going to go through another example of creating a ``Vulnerable`` status effect. Most effects will not work like our regular DoT as they will provide more complex functionality while they are applied, not necessarily at the start of turn.
In case of ``Vulnerable``, once the effect is applied, we need to tell the target to take 50% more damage by subscribing to the target's `takeDamageModification`, and then unsubscribing once the effect is removed.
```c#
public class Vulnerable : StatusEffect
{
	public float amount = 50;

	public void VulnerabilityCalculation(ref int dmg)
	{
		dmg = Mathf.RoundToInt(dmg * ((amount + 100) / 100f));
	}

	public override void OnApply()
	{
		target.takeDamageModification += VulnerabilityCalculation;
	}
	public override void OnRemove()
	{
		target.takeDamageModification -= VulnerabilityCalculation;
	}
}
```
## 4. Status Add-ons
The system provides an easy way to extend the functionality of the status by implementing a status add-on.
Let's say that our Fireball applies the mark when it hits the enemy, and then consumes that mark to deal more damage when it hits it again.
### 1. Extending the Class
First we extend the class from the `IStatusConsumable` interface.
```c#
public class FireMark : StatusEffect, IStatusConsumable, IDamageSource
```
> [!NOTE]
> Check out other [Status Effect Add-ons]().
### 2. Declaring Add-on Specifics
For our `IStatusConsumable` add-on, we are required to declare only one new function- `public void Consume()` let us know what happens when the status in consumed, in this case, we deal more damage.
```c#
public void Consume()
{
	target.TakeDamage(3, this);
}
```

> [!IMPORTANT]
> Find the class in [Status Effect Add-on list]() in order to find the required functions to declare.

> [!TIP]
> We can also just hold the cursor over the inhertied class, choose `Show potential fixes`, and then click on `Implement Interface` in order to automatically generate required functions.

### 3. Finishing Up
Now that we told our status **what** to do, we just need to declare **when** will the status be consumed. In our case when the enemy takes damage from the same ability.
First we create a new function and subscribe it to the targets `OnTakeDamage` action when the status is applied, and remove it once the status is removed. So whenever the target takes damage, we check if it's the fireball ability.
```c#
public override void OnApply()
{
	target.onTakeDamage += CheckForConsumeCondition;
}

public override void OnRemove()
{
	target.onTakeDamage -= CheckForConsumeCondition;
}

public void CheckForConsumeCondition(IDamageSource damageSource, StatManager damagedTarget)
{

}
```
Finally, we can check if the damage sources hit the target as damage source that applied the status. If it did, we `Consume()` the status, and deal the damage.
```c#
public void CheckForConsumeCondition(IDamageSource damageSource, StatManager damagedTarget)
{
	if (damageSource == sourceAbility as IDamageSource)
	{
		Consume();
		CombatManager.instance.onAbilityFinished += (ability) => damagedTarget.GetComponent<StatusManager>().RemoveStatus(this);
	}
}
```















