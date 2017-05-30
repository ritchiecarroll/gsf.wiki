# ArchiveFile.OnOffloadProgress Method 
 

Raises the <a href="E_GSF_Historian_Files_ArchiveFile_OffloadProgress">OffloadProgress</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnOffloadProgress(
	<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> offloadProgress
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnOffloadProgress ( 
	offloadProgress As <a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void OnOffloadProgress(
	<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ offloadProgress
)
```

**F#**<br />
``` F#
abstract OnOffloadProgress : 
        offloadProgress : <a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> -> unit 
override OnOffloadProgress : 
        offloadProgress : <a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnOffloadProgress(offloadProgress);
```


#### Parameters
&nbsp;<dl><dt>offloadProgress</dt><dd>Type: <a href="T_GSF_ProcessProgress_1">GSF.ProcessProgress</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br /><a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit)</a> to send to <a href="E_GSF_Historian_Files_ArchiveFile_OffloadProgress">OffloadProgress</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />