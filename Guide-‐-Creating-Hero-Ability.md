Following this guide step by step is important if you want to make Eren proud _(and also create a cool ability or some<sub>thing idonknow</sub>)_

### Steps
1. [Base Setup](#base-setup)
2. [Applying Status Effects](#applying-status-effects)

## Base Setup
### 1. Creating File
Create a new script and name it as your ability preceded by type of ability. For example: Basic_Fireball or Ultimate_ParadeOfHundredDemons.
![image](https://github.com/user-attachments/assets/121a4c68-47c4-40bc-a267-5af78f84f959)

### 2. Extending Class
Extend the class from the type of that specific type of ability class. If the ability is going to deal damage in any form, it has to inherit [IDamageSource](IDamageSource) as well. More on these later.
```c#
public class BasicAbility_Fireball : BasicAbility, IDamageSource
```

### 3. Declaring Player Input Logic
We will start by overriding `AbilitySetup()` coroutine to add custom logic for player input. For our fireball example, this will allow player to select an enemy.
We will start by calling <code>[AbilityUtils](AbilityUtils).[UserSelection](UserSelection).GetEntity()</code> function that is responsible for handling entity clicks. Since we're working in coroutines, we need to call `yield return new WaitUntil()` in order to wait for target selection before proceeding.  When the target is selected, it is saved in variable `target` to be used later.
At the end, we queue ability to be played in our [CombatManager](CombatManager) and we pass the current ability as `this`.

```c#
protected override IEnumerator AbilitySetup()
{
	yield return new WaitUntil(() => AbilityUtils.UserSelection.GetEntity(out target) != null);

	CombatManager.QueueAbility(this);
}
```
> [!NOTE]
> `yield return new WaitUntil()`- This simply waits until our GetEntity() returns something other than null (enemy) and stores the entity in our target variable.

### 4. Declaring Ability Logic
Now we override `PlayOutAbility()` which determines the actual ability behavior and effects. This is automatically called by [CombatManager](CombatManager) when the queue reaches this ability. This contains all the data and logic for ability including dealing damage, spawning projectiles, vfx, playing animations and so on.
For the fireball example, we will start by instantiating the fireball prefab that contains [Projectile](Projectile) script and we fill in all the data for it.
```c#
Projectile_StraightPath p = Instantiate(projectilePrefab, transform.position, Quaternion.identity);
p.target = target;
p.speed = 4;
```
And at the end, we tell the projectile to deal damage to the target when it reaches it, and we call `FinishAbility()` function to let the system know that we're done.
```c#
p.onTargetReached += () =>
{
	target.GetComponent<StatManager>().TakeDamage(5, this);

	FinishAbility();
};
```
In the end, the coroutine should look like this.
```c#
protected override IEnumerator PlayOutAbility()
{
	Projectile_StraightPath p = Instantiate(projectilePrefab, transform.position, Quaternion.identity);
	p.target = target;
	p.speed = 4;
	p.onTargetReached += () =>
	{
		target.stats.TakeDamage(5, this);

		FinishAbility();
	};

	yield return null;
}
```
> [!NOTE]
> In other cases, this also includes data for spawning vfx on hit, playing animations, procking marks, applying statuses, or any other logic.

### 5. Finishing Ability
Finally, we override `CompleteAbility()` coroutine to let the ability know, what it needs to do once the ability is finished. In this case, we need to reset the target so that the next time we cast ability, target is null and we have to choose it again.
```c#
protected override IEnumerator CompleteAbility()
{
	yield return base.CompleteAbility();

	target = null;
}
```
> [!CAUTION]
> Make sure to call `yield return base.CompleteAbility()` **BEFORE** any other logic so that the system can clean up other necessary stuff.

### 6. Complete Script
Finally, this is what our script should look like.
```c#
public class BasicAbility_Fireball : BasicAbility, IDamageSource
{
        // Stores targeted enemy
	EnemyBehaviour target;
        // Stores fireball prefab
	public Projectile_StraightPath projectilePrefab;

	protected override IEnumerator AbilitySetup()
	{
		yield return new WaitUntil(() => AbilityUtils.UserSelection.GetEntity(out target) != null);

		CombatManager.QueueAbility(this);
	}

	protected override IEnumerator PlayOutAbility()
	{
		Projectile_StraightPath p = Instantiate(projectilePrefab, transform.position, Quaternion.identity);
		p.target = target;
		p.speed = 4;
		p.onTargetReached += () =>
		{
			target.GetComponent<StatManager>().TakeDamage(5, this);

			FinishAbility();
		};

		yield return null;
	}

	protected override IEnumerator CompleteAbility()
	{
		yield return base.CompleteAbility();

		target = null;
	}
```

## Applying Status Effects




