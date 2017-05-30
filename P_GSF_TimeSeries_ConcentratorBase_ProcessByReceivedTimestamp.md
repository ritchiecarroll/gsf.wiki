# ConcentratorBase.ProcessByReceivedTimestamp Property 
 

Gets or sets flag that determines if concentrator should sort measurements by received time.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ProcessByReceivedTimestamp { get; set; }
```

**VB**<br />
``` VB
Public Property ProcessByReceivedTimestamp As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ProcessByReceivedTimestamp {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member ProcessByReceivedTimestamp : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ProcessByReceivedTimestamp();
function set_ProcessByReceivedTimestamp(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks

Setting this value to `true` will make concentrator use the timestamp of measurement reception, which is typically the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> creation time, for sorting and publication. This is useful in scenarios where the concentrator will be receiving very large volumes of data but not necessarily in real-time, such as, reading values from a file where you want data to be sorted and processed as fast as possible.

Setting this value to `true` will force <a href="P_GSF_TimeSeries_ConcentratorBase_UseLocalClockAsRealTime">UseLocalClockAsRealTime</a> to be `true` and <a href="P_GSF_TimeSeries_ConcentratorBase_AllowSortsByArrival">AllowSortsByArrival</a> to be `false`.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />