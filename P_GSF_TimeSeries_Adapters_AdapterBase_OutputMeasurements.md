# AdapterBase.OutputMeasurements Property 
 

Gets or sets output measurements that the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> will produce, if any.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(null)]
[<a href="T_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute">CustomConfigurationEditorAttribute</a>("GSF.TimeSeries.UI.WPF.dll", "GSF.TimeSeries.UI.Editors.MeasurementEditor", 
	null)]
public virtual <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] OutputMeasurements { get; set; }
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(Nothing)>
<<a href="T_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute">CustomConfigurationEditorAttribute</a>("GSF.TimeSeries.UI.WPF.dll", "GSF.TimeSeries.UI.Editors.MeasurementEditor", 
	Nothing)>
Public Overridable Property OutputMeasurements As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>()
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(nullptr)]
[<a href="T_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute">CustomConfigurationEditorAttribute</a>(L"GSF.TimeSeries.UI.WPF.dll", L"GSF.TimeSeries.UI.Editors.MeasurementEditor", 
	nullptr)]
virtual property array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ OutputMeasurements {
	array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ get ();
	void set (array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ value);
}
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(null)>]
[<<a href="T_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute">CustomConfigurationEditorAttribute</a>("GSF.TimeSeries.UI.WPF.dll", "GSF.TimeSeries.UI.Editors.MeasurementEditor", 
	null)>]
abstract OutputMeasurements : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] with get, set
[<<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(null)>]
[<<a href="T_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute">CustomConfigurationEditorAttribute</a>("GSF.TimeSeries.UI.WPF.dll", "GSF.TimeSeries.UI.Editors.MeasurementEditor", 
	null)>]
override OutputMeasurements : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] with get, set
```

**JavaScript**<br />
``` JavaScript
function get_OutputMeasurements();
function set_OutputMeasurements(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[]

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_OutputMeasurements">IAdapter.OutputMeasurements</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />