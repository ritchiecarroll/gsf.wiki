# AdapterBase.InputMeasurementKeys Property 
 

Gets or sets primary keys of input measurements the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> expects, if any.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(null)]
[<a href="T_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute">CustomConfigurationEditorAttribute</a>("GSF.TimeSeries.UI.WPF.dll", "GSF.TimeSeries.UI.Editors.MeasurementEditor", 
	null)]
public virtual <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] InputMeasurementKeys { get; set; }
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(Nothing)>
<<a href="T_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute">CustomConfigurationEditorAttribute</a>("GSF.TimeSeries.UI.WPF.dll", "GSF.TimeSeries.UI.Editors.MeasurementEditor", 
	Nothing)>
Public Overridable Property InputMeasurementKeys As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>()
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
virtual property array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ InputMeasurementKeys {
	array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ get ();
	void set (array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ value);
}
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(null)>]
[<<a href="T_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute">CustomConfigurationEditorAttribute</a>("GSF.TimeSeries.UI.WPF.dll", "GSF.TimeSeries.UI.Editors.MeasurementEditor", 
	null)>]
abstract InputMeasurementKeys : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] with get, set
[<<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(null)>]
[<<a href="T_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute">CustomConfigurationEditorAttribute</a>("GSF.TimeSeries.UI.WPF.dll", "GSF.TimeSeries.UI.Editors.MeasurementEditor", 
	null)>]
override InputMeasurementKeys : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] with get, set
```

**JavaScript**<br />
``` JavaScript
function get_InputMeasurementKeys();
function set_InputMeasurementKeys(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[]

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">IAdapter.InputMeasurementKeys</a><br />

## Remarks
If your adapter needs to receive all measurements, you must explicitly set InputMeasurementKeys to null.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />