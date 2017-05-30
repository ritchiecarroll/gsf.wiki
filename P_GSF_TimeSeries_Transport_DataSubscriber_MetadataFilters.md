# DataSubscriber.MetadataFilters Property 
 

Gets or sets requested meta-data filter expressions to be applied by <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a> before meta-data is sent.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> MetadataFilters { get; set; }
```

**VB**<br />
``` VB
Public Property MetadataFilters As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ MetadataFilters {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
member MetadataFilters : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_MetadataFilters();
function set_MetadataFilters(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
Multiple meta-data filters, such filters for different data tables, should be separated by a semicolon. Specifying fields in the filter expression that do not exist in the data publisher's current meta-data set could cause filter expressions to not be applied and possibly result in no meta-data being received for the specified data table.

## Examples
FILTER MeasurementDetail WHERE SignalType <> 'STAT'; FILTER PhasorDetail WHERE Phase = '+'

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />