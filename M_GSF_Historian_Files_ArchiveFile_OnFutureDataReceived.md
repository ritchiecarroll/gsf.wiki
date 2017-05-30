# ArchiveFile.OnFutureDataReceived Method 
 

Raises the <a href="E_GSF_Historian_Files_ArchiveFile_FutureDataReceived">FutureDataReceived</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnFutureDataReceived(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a> dataPoint
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnFutureDataReceived ( 
	dataPoint As <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnFutureDataReceived(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^ dataPoint
)
```

**F#**<br />
``` F#
abstract OnFutureDataReceived : 
        dataPoint : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> -> unit 
override OnFutureDataReceived : 
        dataPoint : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnFutureDataReceived(dataPoint);
```


#### Parameters
&nbsp;<dl><dt>dataPoint</dt><dd>Type: <a href="T_GSF_Historian_IDataPoint">GSF.Historian.IDataPoint</a><br /><a href="T_GSF_Historian_IDataPoint">IDataPoint</a> to send to <a href="E_GSF_Historian_Files_ArchiveFile_FutureDataReceived">FutureDataReceived</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />