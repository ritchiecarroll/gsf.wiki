# Adapter.ProcessorUsage Property 
 

Gets the % processor utilization of the <a href="T_GSF_Adapters_Adapter">Adapter</a> if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ProcessorUsage { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ProcessorUsage As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ProcessorUsage {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get () sealed;
}
```

**F#**<br />
``` F#
abstract ProcessorUsage : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get
override ProcessorUsage : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_ProcessorUsage();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

#### Implements
<a href="P_GSF_Adapters_IAdapter_ProcessorUsage">IAdapter.ProcessorUsage</a><br />

## Remarks
This method always returns `<a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>` under Mono deployments.

## See Also


#### Reference
<a href="T_GSF_Adapters_Adapter">Adapter Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />