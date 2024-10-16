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