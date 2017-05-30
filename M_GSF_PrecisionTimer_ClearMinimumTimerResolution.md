# PrecisionTimer.ClearMinimumTimerResolution Method 
 

Clears a previously set minimum timer resolution established using <a href="M_GSF_PrecisionTimer_SetMinimumTimerResolution">SetMinimumTimerResolution(Int32)</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void ClearMinimumTimerResolution(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> period
)
```

**VB**<br />
``` VB
Public Shared Sub ClearMinimumTimerResolution ( 
	period As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
static void ClearMinimumTimerResolution(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> period
)
```

**F#**<br />
``` F#
static member ClearMinimumTimerResolution : 
        period : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.PrecisionTimer.ClearMinimumTimerResolution = function(period);
```


#### Parameters
&nbsp;<dl><dt>period</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Minimum timer resolution specified in the previous call to the <a href="M_GSF_PrecisionTimer_SetMinimumTimerResolution">SetMinimumTimerResolution(Int32)</a> function.</dd></dl>

## Remarks

Call this function immediately after you are finished using the <a href="T_GSF_PrecisionTimer">PrecisionTimer</a>. You must match each call to <a href="M_GSF_PrecisionTimer_SetMinimumTimerResolution">SetMinimumTimerResolution(Int32)</a> with a call to ClearMinimumTimerResolution(Int32), specifying the same minimum resolution *period* in both calls. An application can make multiple SetMinimumTimerResolution calls as long as each call is matched with a call to ClearMinimumTimerResolution.

This method is currently ignored under Mono deployments.


## See Also


#### Reference
<a href="T_GSF_PrecisionTimer">PrecisionTimer Class</a><br /><a href="N_GSF">GSF Namespace</a><br />