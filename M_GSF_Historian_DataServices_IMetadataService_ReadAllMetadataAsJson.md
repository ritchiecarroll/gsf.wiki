# IMetadataService.ReadAllMetadataAsJson Method 
 

Reads all metadata from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(ResponseFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Json, UriTemplate = "/metadata/read/json")]
<a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> ReadAllMetadataAsJson()
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(ResponseFormat := <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Json, UriTemplate := "/metadata/read/json")>
Function ReadAllMetadataAsJson As <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(ResponseFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>::Json, UriTemplate = L"/metadata/read/json")]
<a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a>^ ReadAllMetadataAsJson()
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(ResponseFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Json, UriTemplate = "/metadata/read/json")>]
abstract ReadAllMetadataAsJson : unit -> <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> 

```

**JavaScript**<br />
``` JavaScript
function ReadAllMetadataAsJson();
```


#### Return Value
Type: <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a><br />An <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> object.

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_IMetadataService">IMetadataService Interface</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />