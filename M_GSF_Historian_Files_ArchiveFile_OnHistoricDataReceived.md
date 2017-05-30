# ArchiveFile.OnHistoricDataReceived Method 
 

Raises the <a href="E_GSF_Historian_Files_ArchiveFile_HistoricDataReceived">HistoricDataReceived</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnHistoricDataReceived(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a> dataPoint
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnHistoricDataReceived ( 
	dataPoint As <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnHistoricDataReceived(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^ dataPoint
)
```

**F#**<br />
``` F#
abstract OnHistoricDataReceived : 
        dataPoint : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> -> unit 
override OnHistoricDataReceived : 
        dataPoint : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnHistoricDataReceived(dataPoint);
```


#### Parameters
&nbsp;<dl><dt>dataPoint</dt><dd>Type: <a href="T_GSF_Historian_IDataPoint">GSF.Historian.IDataPoint</a><br /><a href="T_GSF_Historian_IDataPoint">IDataPoint</a> to send to <a href="E_GSF_Historian_Files_ArchiveFile_HistoricDataReceived">HistoricDataReceived</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />