# ArchiveFile.OrphanDataReceived Event
 

Occurs when <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> is received for which a <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> or <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> does not exist or is marked as disabled.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>> OrphanDataReceived
```

**VB**<br />
``` VB
Public Event OrphanDataReceived As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^>^ OrphanDataReceived {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member OrphanDataReceived : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_OrphanDataReceived(value);
function remove_OrphanDataReceived(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>))

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />