# IMetadataService.WriteMetadataAsXml Method 
 

Writes *metadata* received in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format to the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb515593" target="_blank">WebInvokeAttribute</a>(Method = "POST", RequestFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Xml, 
	UriTemplate = "/metadata/write/xml")]
void WriteMetadataAsXml(
	<a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> metadata
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/bb515593" target="_blank">WebInvokeAttribute</a>(Method := "POST", RequestFormat := <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Xml, 
	UriTemplate := "/metadata/write/xml")>
Sub WriteMetadataAsXml ( 
	metadata As <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a>
)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb515593" target="_blank">WebInvokeAttribute</a>(Method = L"POST", RequestFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>::Xml, 
	UriTemplate = L"/metadata/write/xml")]
void WriteMetadataAsXml(
	<a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a>^ metadata
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb515593" target="_blank">WebInvokeAttribute</a>(Method = "POST", RequestFormat = <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">WebMessageFormat</a>.Xml, 
	UriTemplate = "/metadata/write/xml")>]
abstract WriteMetadataAsXml : 
        metadata : <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function WriteMetadataAsXml(metadata);
```


#### Parameters
&nbsp;<dl><dt>metadata</dt><dd>Type: <a href="T_GSF_Historian_DataServices_SerializableMetadata">GSF.Historian.DataServices.SerializableMetadata</a><br />An <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> object.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_IMetadataService">IMetadataService Interface</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />