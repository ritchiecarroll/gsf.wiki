# EventTimer.ChangeTimer Method 
 

Modifies the timer. Note, it takes some time for this timer to go into effect.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ChangeTimer(
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> period,
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> dayOffset = null
)
```

**VB**<br />
``` VB
Public Sub ChangeTimer ( 
	period As <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>,
	Optional dayOffset As <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> = Nothing
)
```

**C++**<br />
``` C++
public:
void ChangeTimer(
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> period, 
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> dayOffset = nullptr
)
```

**F#**<br />
``` F#
member ChangeTimer : 
        period : <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> * 
        ?dayOffset : <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> 
(* Defaults:
        let _dayOffset = defaultArg dayOffset null
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function ChangeTimer(period, dayOffset);
```


#### Parameters
&nbsp;<dl><dt>period</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />\[Missing <param name="period"/> documentation for "M:GSF.Threading.EventTimer.ChangeTimer(System.TimeSpan,System.TimeSpan)"\]</dd><dt>dayOffset (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />\[Missing <param name="dayOffset"/> documentation for "M:GSF.Threading.EventTimer.ChangeTimer(System.TimeSpan,System.TimeSpan)"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_EventTimer">EventTimer Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />