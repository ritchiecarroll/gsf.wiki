# MetadataUpdater.UpdateMetadata Method (IDataReader)
 

Updates the <a href="P_GSF_Historian_MetadataProviders_MetadataUpdater_Metadata">Metadata</a> from *readerData*

**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void UpdateMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a> readerData
)
```

**VB**<br />
``` VB
Public Sub UpdateMetadata ( 
	readerData As <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>
)
```

**C++**<br />
``` C++
public:
void UpdateMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>^ readerData
)
```

**F#**<br />
``` F#
member UpdateMetadata : 
        readerData : <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function UpdateMetadata(readerData);
```


#### Parameters
&nbsp;<dl><dt>readerData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">System.Data.IDataReader</a><br /><a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a> providing the new metadata.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*readerData* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*readerData* does not contain 43 columns.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_MetadataUpdater">MetadataUpdater Class</a><br /><a href="Overload_GSF_Historian_MetadataProviders_MetadataUpdater_UpdateMetadata">UpdateMetadata Overload</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />