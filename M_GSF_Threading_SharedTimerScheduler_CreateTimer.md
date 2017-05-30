# SharedTimerScheduler.CreateTimer Method 
 

Creates a <a href="T_GSF_Threading_SharedTimer">SharedTimer</a> using the current <a href="T_GSF_Threading_SharedTimerScheduler">SharedTimerScheduler</a>.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Threading_SharedTimer">SharedTimer</a> CreateTimer(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> interval = 100
)
```

**VB**<br />
``` VB
Public Function CreateTimer ( 
	Optional interval As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 100
) As <a href="T_GSF_Threading_SharedTimer">SharedTimer</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Threading_SharedTimer">SharedTimer</a>^ CreateTimer(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> interval = 100
)
```

**F#**<br />
``` F#
member CreateTimer : 
        ?interval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _interval = defaultArg interval 100
*)
-> <a href="T_GSF_Threading_SharedTimer">SharedTimer</a> 

```

**JavaScript**<br />
``` JavaScript
function CreateTimer(interval);
```


#### Parameters
&nbsp;<dl><dt>interval (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The interval of the timer, default is 100.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Threading_SharedTimer">SharedTimer</a><br />A shared timer instance that fires at the given interval.

## See Also


#### Reference
<a href="T_GSF_Threading_SharedTimerScheduler">SharedTimerScheduler Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />