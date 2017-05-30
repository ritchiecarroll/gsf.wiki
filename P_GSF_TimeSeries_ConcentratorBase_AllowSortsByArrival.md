# ConcentratorBase.AllowSortsByArrival Property 
 

Gets or sets flag that determines whether or not to allow incoming measurements with bad timestamps to be sorted by arrival time.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AllowSortsByArrival { get; set; }
```

**VB**<br />
``` VB
Public Property AllowSortsByArrival As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AllowSortsByArrival {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member AllowSortsByArrival : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_AllowSortsByArrival();
function set_AllowSortsByArrival(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks

Value defaults to `true`, so any incoming measurement with a bad timestamp quality will be sorted according to its arrival time. Setting the property to `false` will cause all measurements with a bad timestamp quality to be discarded. This property will only be considered when <a href="P_GSF_TimeSeries_ConcentratorBase_IgnoreBadTimestamps">IgnoreBadTimestamps</a> is `false`.

Value will be forced to `false` if <a href="P_GSF_TimeSeries_ConcentratorBase_ProcessByReceivedTimestamp">ProcessByReceivedTimestamp</a> is `true`.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />