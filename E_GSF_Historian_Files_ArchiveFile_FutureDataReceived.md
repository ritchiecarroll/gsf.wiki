# ArchiveFile.FutureDataReceived Event
 

Occurs when <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> is received with <a href="T_GSF_Historian_TimeTag">TimeTag</a> ahead of the local clock by more than the <a href="P_GSF_Historian_Files_ArchiveFile_LeadTimeTolerance">LeadTimeTolerance</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>> FutureDataReceived
```

**VB**<br />
``` VB
Public Event FutureDataReceived As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^>^ FutureDataReceived {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member FutureDataReceived : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_FutureDataReceived(value);
function remove_FutureDataReceived(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>))

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />