# ITimeSeriesValue.Timestamp Property 
 

Gets or sets exact timestamp, in ticks, of the data represented by this <a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="T_GSF_Ticks">Ticks</a> Timestamp { get; set; }
```

**VB**<br />
``` VB
Property Timestamp As <a href="T_GSF_Ticks">Ticks</a>
	Get
	Set
```

**C++**<br />
``` C++
property <a href="T_GSF_Ticks">Ticks</a> Timestamp {
	<a href="T_GSF_Ticks">Ticks</a> get ();
	void set (<a href="T_GSF_Ticks">Ticks</a> value);
}
```

**F#**<br />
``` F#
abstract Timestamp : <a href="T_GSF_Ticks">Ticks</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Timestamp();
function set_Timestamp(value);
```


#### Property Value
Type: <a href="T_GSF_Ticks">Ticks</a>

## Remarks
The value of this property represents the number of 100-nanosecond intervals that have elapsed since 12:00:00 midnight, January 1, 0001.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue Interface</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />