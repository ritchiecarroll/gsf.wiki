# PrecisionTimer.SetMinimumTimerResolution Method 
 

Requests a minimum resolution for periodic timers such as the <a href="T_GSF_PrecisionTimer">PrecisionTimer</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void SetMinimumTimerResolution(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> period
)
```

**VB**<br />
``` VB
Public Shared Sub SetMinimumTimerResolution ( 
	period As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
static void SetMinimumTimerResolution(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> period
)
```

**F#**<br />
``` F#
static member SetMinimumTimerResolution : 
        period : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.PrecisionTimer.SetMinimumTimerResolution = function(period);
```


#### Parameters
&nbsp;<dl><dt>period</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Minimum timer resolution, in milliseconds, for the application. A lower value specifies a higher (more accurate) resolution.</dd></dl>

## Remarks

Call this function immediately before using the <a href="T_GSF_PrecisionTimer">PrecisionTimer</a> and call <a href="M_GSF_PrecisionTimer_ClearMinimumTimerResolution">ClearMinimumTimerResolution(Int32)</a> immediately after you are finished using the PrecisionTimer. You must match each call to SetMinimumTimerResolution(Int32) with a call to ClearMinimumTimerResolution specifying the same minimum resolution *period* in both calls. An application can make multiple ClearMinimumTimerResolution calls as long as each call is matched with a call to ClearMinimumTimerResolution. This function affects a global Windows setting. Windows uses the lowest value (that is, highest resolution) requested by any process. Setting a higher resolution can improve the accuracy of time-out intervals in wait functions. However, it can also reduce overall system performance, because the thread scheduler switches tasks more often. High resolutions can also prevent the CPU power management system from entering power-saving modes. See timeBeginPeriod Windows API for more information.

This method is currently ignored under Mono deployments.


## See Also


#### Reference
<a href="T_GSF_PrecisionTimer">PrecisionTimer Class</a><br /><a href="N_GSF">GSF Namespace</a><br />