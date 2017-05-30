# EventTimer.CreateMinutes Method 
 

Creates a <a href="T_GSF_Threading_EventTimer">EventTimer</a> on the specified interval.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Threading_EventTimer">EventTimer</a> CreateMinutes(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> periodInMinutes,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dayOffsetInMinutes = 0
)
```

**VB**<br />
``` VB
Public Shared Function CreateMinutes ( 
	periodInMinutes As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	Optional dayOffsetInMinutes As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 0
) As <a href="T_GSF_Threading_EventTimer">EventTimer</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Threading_EventTimer">EventTimer</a>^ CreateMinutes(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> periodInMinutes, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dayOffsetInMinutes = 0
)
```

**F#**<br />
``` F#
static member CreateMinutes : 
        periodInMinutes : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?dayOffsetInMinutes : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
(* Defaults:
        let _dayOffsetInMinutes = defaultArg dayOffsetInMinutes 0
*)
-> <a href="T_GSF_Threading_EventTimer">EventTimer</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.EventTimer.CreateMinutes = function(periodInMinutes, dayOffsetInMinutes);
```


#### Parameters
&nbsp;<dl><dt>periodInMinutes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />How often the time will reset</dd><dt>dayOffsetInMinutes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The offset as represented in UTC time when the event should fire</dd></dl>

#### Return Value
Type: <a href="T_GSF_Threading_EventTimer">EventTimer</a><br />\[Missing <returns> documentation for "M:GSF.Threading.EventTimer.CreateMinutes(System.Double,System.Double)"\]

## See Also


#### Reference
<a href="T_GSF_Threading_EventTimer">EventTimer Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />