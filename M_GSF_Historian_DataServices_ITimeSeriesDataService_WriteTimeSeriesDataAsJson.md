# ITimeSeriesDataService.WriteTimeSeriesDataAsJson Method 
 

Writes *data* received in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format to the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb515593" target="_blank">WebInvokeAttribute</a>(Method = "POST", RequestFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Json, 
	UriTemplate = "/timeseriesdata/write/json")]
void WriteTimeSeriesDataAsJson(
	<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> data
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/bb515593" target="_blank">WebInvokeAttribute</a>(Method := "POST", RequestFormat := <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Json, 
	UriTemplate := "/timeseriesdata/write/json")>
Sub WriteTimeSeriesDataAsJson ( 
	data As <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>
)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb515593" target="_blank">WebInvokeAttribute</a>(Method = L"POST", RequestFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>::Json, 
	UriTemplate = L"/timeseriesdata/write/json")]
void WriteTimeSeriesDataAsJson(
	<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>^ data
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb515593" target="_blank">WebInvokeAttribute</a>(Method = "POST", RequestFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Json, 
	UriTemplate = "/timeseriesdata/write/json")>]
abstract WriteTimeSeriesDataAsJson : 
        data : <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function WriteTimeSeriesDataAsJson(data);
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">GSF.Historian.DataServices.SerializableTimeSeriesData</a><br />An <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> object.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_ITimeSeriesDataService">ITimeSeriesDataService Interface</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />