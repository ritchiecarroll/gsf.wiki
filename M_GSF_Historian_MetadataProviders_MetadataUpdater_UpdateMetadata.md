# MetadataUpdater.UpdateMetadata Method (DataTable)
 

Updates the <a href="P_GSF_Historian_MetadataProviders_MetadataUpdater_Metadata">Metadata</a> from *tableData*

**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void UpdateMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> tableData
)
```

**VB**<br />
``` VB
Public Sub UpdateMetadata ( 
	tableData As <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a>
)
```

**C++**<br />
``` C++
public:
void UpdateMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a>^ tableData
)
```

**F#**<br />
``` F#
member UpdateMetadata : 
        tableData : <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function UpdateMetadata(tableData);
```


#### Parameters
&nbsp;<dl><dt>tableData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">System.Data.DataTable</a><br /><a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> containing the new metadata.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*tableData* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*tableData* does not contain 43 columns.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_MetadataUpdater">MetadataUpdater Class</a><br /><a href="Overload_GSF_Historian_MetadataProviders_MetadataUpdater_UpdateMetadata">UpdateMetadata Overload</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />