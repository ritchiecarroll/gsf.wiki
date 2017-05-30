# ArchiveFileAllocationTable.DataPointsReceived Property 
 

Gets or sets the number <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s received by the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for archival.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DataPointsReceived { get; set; }
```

**VB**<br />
``` VB
Public Property DataPointsReceived As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DataPointsReceived {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member DataPointsReceived : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DataPointsReceived();
function set_DataPointsReceived(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not positive or zero.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFileAllocationTable">ArchiveFileAllocationTable Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />