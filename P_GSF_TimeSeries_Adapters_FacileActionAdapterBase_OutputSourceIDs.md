# FacileActionAdapterBase.OutputSourceIDs Property 
 

Gets or sets <a href="P_GSF_TimeSeries_MeasurementKey_Source">Source</a> values used to filter output measurements.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] OutputSourceIDs { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property OutputSourceIDs As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ OutputSourceIDs {
	array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ get ();
	void set (array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ value);
}
```

**F#**<br />
``` F#
abstract OutputSourceIDs : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] with get, set
override OutputSourceIDs : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] with get, set
```

**JavaScript**<br />
``` JavaScript
function get_OutputSourceIDs();
function set_OutputSourceIDs(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IActionAdapter_OutputSourceIDs">IActionAdapter.OutputSourceIDs</a><br />

## Remarks
This allows an adapter to associate itself with entire collections of measurements based on the source of the measurement keys. Set to `null` apply no filter.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_FacileActionAdapterBase">FacileActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />