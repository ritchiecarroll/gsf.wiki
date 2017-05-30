# EventTimer.Create Method 
 

Creates a <a href="T_GSF_Threading_EventTimer">EventTimer</a> on the specified interval.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Threading_EventTimer">EventTimer</a> Create(
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> period,
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> dayOffset = null
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	period As <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>,
	Optional dayOffset As <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> = Nothing
) As <a href="T_GSF_Threading_EventTimer">EventTimer</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Threading_EventTimer">EventTimer</a>^ Create(
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> period, 
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> dayOffset = nullptr
)
```

**F#**<br />
``` F#
static member Create : 
        period : <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> * 
        ?dayOffset : <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> 
(* Defaults:
        let _dayOffset = defaultArg dayOffset null
*)
-> <a href="T_GSF_Threading_EventTimer">EventTimer</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.EventTimer.Create = function(period, dayOffset);
```


#### Parameters
&nbsp;<dl><dt>period</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />How often the time will reset</dd><dt>dayOffset (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />The offset as represented in UTC time when the event should fire</dd></dl>

#### Return Value
Type: <a href="T_GSF_Threading_EventTimer">EventTimer</a><br />\[Missing <returns> documentation for "M:GSF.Threading.EventTimer.Create(System.TimeSpan,System.TimeSpan)"\]

## See Also


#### Reference
<a href="T_GSF_Threading_EventTimer">EventTimer Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />