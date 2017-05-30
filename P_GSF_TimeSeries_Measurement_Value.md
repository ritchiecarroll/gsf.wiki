# Measurement.Value Property 
 

Gets or sets the raw measurement value that is not offset by <a href="P_GSF_TimeSeries_Measurement_Adder">Adder</a> and <a href="P_GSF_TimeSeries_Measurement_Multiplier">Multiplier</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Value { get; set; }
```

**VB**<br />
``` VB
Public Property Value As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Value {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract Value : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set
override Value : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Value();
function set_Value(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Raw value of this <a href="T_GSF_TimeSeries_Measurement">Measurement</a> (i.e., value that is not offset by <a href="P_GSF_TimeSeries_Measurement_Adder">Adder</a> and <a href="P_GSF_TimeSeries_Measurement_Multiplier">Multiplier</a>).

#### Implements
<a href="P_GSF_TimeSeries_ITimeSeriesValue_1_Value">ITimeSeriesValue(T).Value</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Measurement">Measurement Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />