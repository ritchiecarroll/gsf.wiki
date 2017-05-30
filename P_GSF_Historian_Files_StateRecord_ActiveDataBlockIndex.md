# StateRecord.ActiveDataBlockIndex Property 
 

Gets or sets the 0-based index of the active <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> for the <a href="P_GSF_Historian_Files_StateRecord_HistorianID">HistorianID</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ActiveDataBlockIndex { get; set; }
```

**VB**<br />
``` VB
Public Property ActiveDataBlockIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ActiveDataBlockIndex {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member ActiveDataBlockIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ActiveDataBlockIndex();
function set_ActiveDataBlockIndex(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
Index is persisted to disk as 1-based index for backwards compatibility.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_StateRecord">StateRecord Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />