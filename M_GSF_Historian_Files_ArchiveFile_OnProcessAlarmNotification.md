# ArchiveFile.OnProcessAlarmNotification Method 
 

Raises the <a href="E_GSF_Historian_Files_ArchiveFile_ProcessAlarmNotification">ProcessAlarmNotification</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnProcessAlarmNotification(
	<a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> pointState
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnProcessAlarmNotification ( 
	pointState As <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnProcessAlarmNotification(
	<a href="T_GSF_Historian_Files_StateRecord">StateRecord</a>^ pointState
)
```

**F#**<br />
``` F#
abstract OnProcessAlarmNotification : 
        pointState : <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> -> unit 
override OnProcessAlarmNotification : 
        pointState : <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnProcessAlarmNotification(pointState);
```


#### Parameters
&nbsp;<dl><dt>pointState</dt><dd>Type: <a href="T_GSF_Historian_Files_StateRecord">GSF.Historian.Files.StateRecord</a><br /><a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> to send to <a href="E_GSF_Historian_Files_ArchiveFile_ProcessAlarmNotification">ProcessAlarmNotification</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />