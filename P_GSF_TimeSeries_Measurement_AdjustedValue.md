# Measurement.AdjustedValue Property 
 

Gets the adjusted numeric value of this measurement, taking into account the specified <a href="P_GSF_TimeSeries_Measurement_Adder">Adder</a> and <a href="P_GSF_TimeSeries_Measurement_Multiplier">Multiplier</a> offsets.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> AdjustedValue { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property AdjustedValue As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> AdjustedValue {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get () sealed;
}
```

**F#**<br />
``` F#
abstract AdjustedValue : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get
override AdjustedValue : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_AdjustedValue();

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br /><a href="P_GSF_TimeSeries_Measurement_Value">Value</a> offset by <a href="P_GSF_TimeSeries_Measurement_Adder">Adder</a> and <a href="P_GSF_TimeSeries_Measurement_Multiplier">Multiplier</a> (i.e., `<a href="P_GSF_TimeSeries_Measurement_Value">Value</a> * <a href="P_GSF_TimeSeries_Measurement_Multiplier">Multiplier</a> + <a href="P_GSF_TimeSeries_Measurement_Adder">Adder</a>`).

#### Implements
<a href="P_GSF_TimeSeries_IMeasurement_AdjustedValue">IMeasurement.AdjustedValue</a><br />

## Remarks
Note that returned value will be offset by <a href="P_GSF_TimeSeries_Measurement_Adder">Adder</a> and <a href="P_GSF_TimeSeries_Measurement_Multiplier">Multiplier</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Measurement">Measurement Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />