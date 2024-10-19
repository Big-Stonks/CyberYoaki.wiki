Following this guide step by step is important if you want to make Eren proud _(and also create a cool ability or some<sub>thing idonknow</sub>)_

### Steps
1. [Base Setup](#base-setup)

## Base Setup
1. Create a new script and name it as your ability preceded by type of ability. For example: Basic_Fireball or Ultimate_ParadeOfHundredDemons.
![image](https://github.com/user-attachments/assets/121a4c68-47c4-40bc-a267-5af78f84f959)

2. Extend the class from the type of ability from the class that is that of the type. If the ability is going to deal damage in any form, it has to inherit [IDamageSource](IDamageSource) as well. More on these later.
```c#
public class BasicAbility_Fireball : BasicAbility, IDamageSource
```

3. We will start by overriding `AbilitySetup()` coroutine to add custom logic for player input. For our fireball example, this will allow player to select an enemy.
We will start by calling <span style="color:red">[AbilityUtils](AbilityUtils).[UserSelection](UserSelection).GetEntity()</span> function that is responsible for handling entity clicks. Since we're working in coroutines, we need to call `yield return new WaitUntil()` in order to wait for target selection before proceeding.

```c#
protected override IEnumerator AbilitySetup()
{
	yield return new WaitUntil(() => AbilityUtils.UserSelection.GetEntity(out target) != null);

	CombatManager.QueueAbility(this);
}
```







