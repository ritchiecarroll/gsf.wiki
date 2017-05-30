# MetadataUpdater.UpdateMetadata Method (Stream, SerializationFormat)
 

Updates the <a href="P_GSF_Historian_MetadataProviders_MetadataUpdater_Metadata">Metadata</a> from *streamData*

**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void UpdateMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> streamData,
	<a href="T_GSF_SerializationFormat">SerializationFormat</a> dataFormat
)
```

**VB**<br />
``` VB
Public Sub UpdateMetadata ( 
	streamData As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	dataFormat As <a href="T_GSF_SerializationFormat">SerializationFormat</a>
)
```

**C++**<br />
``` C++
public:
void UpdateMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ streamData, 
	<a href="T_GSF_SerializationFormat">SerializationFormat</a> dataFormat
)
```

**F#**<br />
``` F#
member UpdateMetadata : 
        streamData : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        dataFormat : <a href="T_GSF_SerializationFormat">SerializationFormat</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function UpdateMetadata(streamData, dataFormat);
```


#### Parameters
&nbsp;<dl><dt>streamData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> containing serialized <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a>.</dd><dt>dataFormat</dt><dd>Type: <a href="T_GSF_SerializationFormat">GSF.SerializationFormat</a><br /><a href="T_GSF_SerializationFormat">SerializationFormat</a> in which the <a href="T_GSF_Historian_DataServices_SerializableMetadata">SerializableMetadata</a> was serialized to *streamData*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_MetadataUpdater">MetadataUpdater Class</a><br /><a href="Overload_GSF_Historian_MetadataProviders_MetadataUpdater_UpdateMetadata">UpdateMetadata Overload</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />