# ITimeSeriesDataService.ReadSelectCurrentTimeSeriesDataAsJson Method 
 

Reads current time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(ResponseFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Json, UriTemplate = "/timeseriesdata/read/current/{idList}/json")]
<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> ReadSelectCurrentTimeSeriesDataAsJson(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> idList
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(ResponseFormat := <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Json, UriTemplate := "/timeseriesdata/read/current/{idList}/json")>
Function ReadSelectCurrentTimeSeriesDataAsJson ( 
	idList As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(ResponseFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>::Json, UriTemplate = L"/timeseriesdata/read/current/{idList}/json")]
<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>^ ReadSelectCurrentTimeSeriesDataAsJson(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ idList
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(ResponseFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Json, UriTemplate = "/timeseriesdata/read/current/{idList}/json")>]
abstract ReadSelectCurrentTimeSeriesDataAsJson : 
        idList : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> 

```

**JavaScript**<br />
``` JavaScript
function ReadSelectCurrentTimeSeriesDataAsJson(idList);
```


#### Parameters
&nbsp;<dl><dt>idList</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A comma or semi-colon delimited list of IDs for which current time-series data is to be read.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a><br />An <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> object.

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_ITimeSeriesDataService">ITimeSeriesDataService Interface</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />