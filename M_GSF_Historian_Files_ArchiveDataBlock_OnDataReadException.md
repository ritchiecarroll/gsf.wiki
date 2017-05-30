# ArchiveDataBlock.OnDataReadException Method 
 

Raises the <a href="E_GSF_Historian_Files_ArchiveDataBlock_DataReadException">DataReadException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnDataReadException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> ex
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnDataReadException ( 
	ex As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnDataReadException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ ex
)
```

**F#**<br />
``` F#
abstract OnDataReadException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
override OnDataReadException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnDataReadException(ex);
```


#### Parameters
&nbsp;<dl><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to send to <a href="E_GSF_Historian_Files_ArchiveDataBlock_DataReadException">DataReadException</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />