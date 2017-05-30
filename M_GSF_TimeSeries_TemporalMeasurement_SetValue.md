# TemporalMeasurement.SetValue Method 
 

Sets numeric value and timestamp, as ticks, of this <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SetValue(
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value
)
```

**VB**<br />
``` VB
Public Function SetValue ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SetValue(
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value
)
```

**F#**<br />
``` F#
member SetValue : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function SetValue(timestamp, value);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />New timestamp, in ticks, for <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a>.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />New value for <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a>, only stored if *timestamp* are newer than current <a href="T_GSF_Ticks">Ticks</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if value was updated; otherwise `false`.

## Remarks

Operation will only store a value that is newer than the cached value.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />