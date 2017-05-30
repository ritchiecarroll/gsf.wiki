# TimeSortedArchiveFileScanner.Read Method 
 

Reads all <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>s in time sorted order for the specified historian IDs.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> Read()
```

**VB**<br />
``` VB
Public Function Read As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ Read() sealed
```

**F#**<br />
``` F#
abstract Read : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> 
override Read : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> 
```

**JavaScript**<br />
``` JavaScript
function Read();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)<br />Each <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> for the specified historian IDs.

#### Implements
<a href="M_GSF_Historian_Files_IArchiveFileScanner_Read">IArchiveFileScanner.Read()</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_Files_TimeSortedArchiveFileScanner">TimeSortedArchiveFileScanner Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />