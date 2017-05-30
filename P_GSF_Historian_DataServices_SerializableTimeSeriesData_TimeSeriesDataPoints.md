# SerializableTimeSeriesData.TimeSeriesDataPoints Property 
 

Gets or sets the <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a>s contained in the <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>]
public <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a>[] TimeSeriesDataPoints { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>>
Public Property TimeSeriesDataPoints As <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a>()
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>]
property array<<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a>^>^ TimeSeriesDataPoints {
	array<<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a>^>^ get ();
	void set (array<<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a>^>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>>]
member TimeSeriesDataPoints : <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a>[] with get, set

```

**JavaScript**<br />
``` JavaScript
function get_TimeSeriesDataPoints();
function set_TimeSeriesDataPoints(value);
```


#### Property Value
Type: <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a>[]

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData Class</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />