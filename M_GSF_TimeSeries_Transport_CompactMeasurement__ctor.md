# CompactMeasurement Constructor (IMeasurement, SignalIndexCache, Boolean, Int64[], Int32, Boolean)
 

Creates a new <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a> from an existing <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CompactMeasurement(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement,
	<a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a> signalIndexCache,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeTime = true,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a>[] baseTimeOffsets = null,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeIndex = 0,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useMillisecondResolution = false
)
```

**VB**<br />
``` VB
Public Sub New ( 
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>,
	signalIndexCache As <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a>,
	Optional includeTime As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional baseTimeOffsets As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>() = Nothing,
	Optional timeIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 0,
	Optional useMillisecondResolution As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
CompactMeasurement(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement, 
	<a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a>^ signalIndexCache, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeTime = true, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>>^ baseTimeOffsets = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeIndex = 0, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useMillisecondResolution = false
)
```

**F#**<br />
``` F#
new : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> * 
        signalIndexCache : <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a> * 
        ?includeTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?baseTimeOffsets : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a>[] * 
        ?timeIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?useMillisecondResolution : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _includeTime = defaultArg includeTime true
        let _baseTimeOffsets = defaultArg baseTimeOffsets null
        let _timeIndex = defaultArg timeIndex 0
        let _useMillisecondResolution = defaultArg useMillisecondResolution false
*)
-> CompactMeasurement
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.CompactMeasurement = function(measurement, signalIndexCache, includeTime, baseTimeOffsets, timeIndex, useMillisecondResolution);
```


#### Parameters
&nbsp;<dl><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br />Source <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</dd><dt>signalIndexCache</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">GSF.TimeSeries.Transport.SignalIndexCache</a><br />Signal index cache used to serialize or deserialize runtime information.</dd><dt>includeTime (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to `true` to include time in serialized packet; otherwise `false`.</dd><dt>baseTimeOffsets (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a>[]<br />Base time offset array - set to `null` to use full fidelity measurement time.</dd><dt>timeIndex (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Time index to use for base offset.</dd><dt>useMillisecondResolution (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if millisecond resolution is in use for this serialization.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_CompactMeasurement__ctor">CompactMeasurement Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />