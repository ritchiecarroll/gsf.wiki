# ImmediateMeasurements.Item Property 
 

We retrieve adjusted measurement values within time tolerance of concentrator real-time.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> this[
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> id
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	id As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> default[<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^ id] {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get (<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^ id);
}
```

**F#**<br />
``` F#
member Item : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_Item(id);

```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementKey">GSF.TimeSeries.MeasurementKey</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> representing the measurement ID.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> representing the adjusted measurement value.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ImmediateMeasurements">ImmediateMeasurements Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />