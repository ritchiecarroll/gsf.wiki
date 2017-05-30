# IMeasurement.AdjustedValue Property 
 

Gets the adjusted numeric value of this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>, taking into account the specified <a href="P_GSF_TimeSeries_IMeasurement_Adder">Adder</a> and <a href="P_GSF_TimeSeries_IMeasurement_Multiplier">Multiplier</a> offsets.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> AdjustedValue { get; }
```

**VB**<br />
``` VB
ReadOnly Property AdjustedValue As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
```

**C++**<br />
``` C++
property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> AdjustedValue {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get ();
}
```

**F#**<br />
``` F#
abstract AdjustedValue : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_AdjustedValue();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

## Remarks

Implementers need to account for <a href="P_GSF_TimeSeries_IMeasurement_Adder">Adder</a> and <a href="P_GSF_TimeSeries_IMeasurement_Multiplier">Multiplier</a> in return value, e.g.:<br />`return <a href="P_GSF_TimeSeries_ITimeSeriesValue_1_Value">Value</a> * <a href="P_GSF_TimeSeries_IMeasurement_Multiplier">Multiplier</a> + <a href="P_GSF_TimeSeries_IMeasurement_Adder">Adder</a>`


## See Also


#### Reference
<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement Interface</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />