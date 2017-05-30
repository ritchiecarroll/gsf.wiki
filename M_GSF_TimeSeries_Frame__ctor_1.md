# Frame Constructor (Ticks, Int32)
 

Constructs a new <a href="T_GSF_TimeSeries_Frame">Frame</a> given the specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Frame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> expectedMeasurements = -1
)
```

**VB**<br />
``` VB
Public Sub New ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	Optional expectedMeasurements As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = -1
)
```

**C++**<br />
``` C++
public:
Frame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> expectedMeasurements = -1
)
```

**F#**<br />
``` F#
new : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        ?expectedMeasurements : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _expectedMeasurements = defaultArg expectedMeasurements -1
*)
-> Frame
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Frame = function(timestamp, expectedMeasurements);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Timestamp, in ticks, for this <a href="T_GSF_TimeSeries_Frame">Frame</a>.</dd><dt>expectedMeasurements (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Expected number of measurements for the <a href="T_GSF_TimeSeries_Frame">Frame</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Frame">Frame Class</a><br /><a href="Overload_GSF_TimeSeries_Frame__ctor">Frame Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />