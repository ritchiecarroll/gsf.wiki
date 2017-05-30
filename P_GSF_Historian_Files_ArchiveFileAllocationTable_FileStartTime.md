# ArchiveFileAllocationTable.FileStartTime Property 
 

Gets or sets the <a href="T_GSF_Historian_TimeTag">TimeTag</a> of the oldest <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_TimeTag">TimeTag</a> FileStartTime { get; set; }
```

**VB**<br />
``` VB
Public Property FileStartTime As <a href="T_GSF_Historian_TimeTag">TimeTag</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Historian_TimeTag">TimeTag</a>^ FileStartTime {
	<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ get ();
	void set (<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ value);
}
```

**F#**<br />
``` F#
member FileStartTime : <a href="T_GSF_Historian_TimeTag">TimeTag</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_FileStartTime();
function set_FileStartTime(value);
```


#### Property Value
Type: <a href="T_GSF_Historian_TimeTag">TimeTag</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not between 01/01/1995 and 01/19/2063.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFileAllocationTable">ArchiveFileAllocationTable Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />