# PrecisionInputTimer.Detach Method 
 

Detach from the <a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Detach(
	ref <a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a> timer
)
```

**VB**<br />
``` VB
Public Shared Sub Detach ( 
	ByRef timer As <a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a>
)
```

**C++**<br />
``` C++
public:
static void Detach(
	<a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a>^% timer
)
```

**F#**<br />
``` F#
static member Detach : 
        timer : <a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a> byref -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.PrecisionInputTimer.Detach = function(timer);
```


#### Parameters
&nbsp;<dl><dt>timer</dt><dd>Type: <a href="T_GSF_TimeSeries_PrecisionInputTimer">GSF.TimeSeries.PrecisionInputTimer</a><br />Timer instance to detach from.</dd></dl>

## Remarks
Timer reference will be set to `null` after detach.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />