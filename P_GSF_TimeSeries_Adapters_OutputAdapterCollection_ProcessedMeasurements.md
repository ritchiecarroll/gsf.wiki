# OutputAdapterCollection.ProcessedMeasurements Property 
 

Gets the total number of measurements processed and destined for archive thus far by each <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a> implementation in the <a href="T_GSF_TimeSeries_Adapters_OutputAdapterCollection">OutputAdapterCollection</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> ProcessedMeasurements { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property ProcessedMeasurements As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> ProcessedMeasurements {
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> get () override;
}
```

**F#**<br />
``` F#
abstract ProcessedMeasurements : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> with get
override ProcessedMeasurements : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_ProcessedMeasurements();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_ProcessedMeasurements">IAdapter.ProcessedMeasurements</a><br /><a href="P_GSF_TimeSeries_Adapters_IAdapter_ProcessedMeasurements">IAdapter.ProcessedMeasurements</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterCollection">OutputAdapterCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />