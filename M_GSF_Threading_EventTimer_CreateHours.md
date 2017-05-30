# EventTimer.CreateHours Method 
 

Creates a <a href="T_GSF_Threading_EventTimer">EventTimer</a> on the specified interval.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Threading_EventTimer">EventTimer</a> CreateHours(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> periodInHours,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dayOffsetInHours = 0
)
```

**VB**<br />
``` VB
Public Shared Function CreateHours ( 
	periodInHours As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	Optional dayOffsetInHours As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 0
) As <a href="T_GSF_Threading_EventTimer">EventTimer</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Threading_EventTimer">EventTimer</a>^ CreateHours(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> periodInHours, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dayOffsetInHours = 0
)
```

**F#**<br />
``` F#
static member CreateHours : 
        periodInHours : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?dayOffsetInHours : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
(* Defaults:
        let _dayOffsetInHours = defaultArg dayOffsetInHours 0
*)
-> <a href="T_GSF_Threading_EventTimer">EventTimer</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.EventTimer.CreateHours = function(periodInHours, dayOffsetInHours);
```


#### Parameters
&nbsp;<dl><dt>periodInHours</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />How often the time will reset</dd><dt>dayOffsetInHours (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The offset as represented in UTC time when the event should fire</dd></dl>

#### Return Value
Type: <a href="T_GSF_Threading_EventTimer">EventTimer</a><br />\[Missing <returns> documentation for "M:GSF.Threading.EventTimer.CreateHours(System.Double,System.Double)"\]

## See Also


#### Reference
<a href="T_GSF_Threading_EventTimer">EventTimer Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />