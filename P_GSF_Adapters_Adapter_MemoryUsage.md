# Adapter.MemoryUsage Property 
 

Gets the memory utilization of the <a href="T_GSF_Adapters_Adapter">Adapter</a> in bytes if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a>, otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> MemoryUsage { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property MemoryUsage As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> MemoryUsage {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get () sealed;
}
```

**F#**<br />
``` F#
abstract MemoryUsage : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get
override MemoryUsage : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_MemoryUsage();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

#### Implements
<a href="P_GSF_Adapters_IAdapter_MemoryUsage">IAdapter.MemoryUsage</a><br />

## Remarks

MemoryUsage gets updated only after a full blocking collection by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a> (e.g. <a href="http://msdn2.microsoft.com/en-us/library/xe0c2357" target="_blank">Collect()</a>).

This method always returns `<a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>` under Mono deployments.


## See Also


#### Reference
<a href="T_GSF_Adapters_Adapter">Adapter Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />