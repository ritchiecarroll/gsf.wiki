# PrecisionInputTimer.Attach Method 
 

Attach to a <a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a> for the specified *framesPerSecond*.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a> Attach(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> framesPerSecond,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler = null
)
```

**VB**<br />
``` VB
Public Shared Function Attach ( 
	framesPerSecond As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	Optional exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>) = Nothing
) As <a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a>^ Attach(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> framesPerSecond, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler = nullptr
)
```

**F#**<br />
``` F#
static member Attach : 
        framesPerSecond : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> 
(* Defaults:
        let _exceptionHandler = defaultArg exceptionHandler null
*)
-> <a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.PrecisionInputTimer.Attach = function(framesPerSecond, exceptionHandler);
```


#### Parameters
&nbsp;<dl><dt>framesPerSecond</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Desired frames per second for the input timer.</dd><dt>exceptionHandler (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Optional delegate to handle exception reporting from the timer.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a><br />A <a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a> that can be used for the specified *framesPerSecond*.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />