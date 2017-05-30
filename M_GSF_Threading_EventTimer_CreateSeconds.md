# EventTimer.CreateSeconds Method 
 

Creates a <a href="T_GSF_Threading_EventTimer">EventTimer</a> on the specified interval.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Threading_EventTimer">EventTimer</a> CreateSeconds(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> periodInSecond,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dayOffsetInSecond = 0
)
```

**VB**<br />
``` VB
Public Shared Function CreateSeconds ( 
	periodInSecond As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	Optional dayOffsetInSecond As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 0
) As <a href="T_GSF_Threading_EventTimer">EventTimer</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Threading_EventTimer">EventTimer</a>^ CreateSeconds(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> periodInSecond, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dayOffsetInSecond = 0
)
```

**F#**<br />
``` F#
static member CreateSeconds : 
        periodInSecond : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?dayOffsetInSecond : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
(* Defaults:
        let _dayOffsetInSecond = defaultArg dayOffsetInSecond 0
*)
-> <a href="T_GSF_Threading_EventTimer">EventTimer</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.EventTimer.CreateSeconds = function(periodInSecond, dayOffsetInSecond);
```


#### Parameters
&nbsp;<dl><dt>periodInSecond</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />How often the time will reset</dd><dt>dayOffsetInSecond (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The offset as represented in UTC time when the event should fire</dd></dl>

#### Return Value
Type: <a href="T_GSF_Threading_EventTimer">EventTimer</a><br />\[Missing <returns> documentation for "M:GSF.Threading.EventTimer.CreateSeconds(System.Double,System.Double)"\]

## See Also


#### Reference
<a href="T_GSF_Threading_EventTimer">EventTimer Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />