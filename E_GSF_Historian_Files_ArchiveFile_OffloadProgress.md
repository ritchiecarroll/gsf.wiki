# ArchiveFile.OffloadProgress Event
 

Occurs when an historic <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> is being offloaded.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>> OffloadProgress
```

**VB**<br />
``` VB
Public Event OffloadProgress As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^>^ OffloadProgress {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^>^ value);
}
```

**F#**<br />
``` F#
member OffloadProgress : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>>

```

**JavaScript**<br />
``` JavaScript
function add_OffloadProgress(value);
function remove_OffloadProgress(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)))

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />