# IAdapterCollection.DataMember Property 
 

Gets or sets specific data member (e.g., table name) in <a href="P_GSF_TimeSeries_Adapters_IAdapter_DataSource">DataSource</a> used to initialize this <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> DataMember { get; set; }
```

**VB**<br />
``` VB
Property DataMember As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ DataMember {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
abstract DataMember : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DataMember();
function set_DataMember(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
Table name specified in DataMember from <a href="P_GSF_TimeSeries_Adapters_IAdapter_DataSource">DataSource</a> is expected to have the following table column names:<br /> ID, AdapterName, AssemblyName, TypeName, ConnectionString<br /> ID column type should be integer based, all other column types are expected to be string based.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection Interface</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />