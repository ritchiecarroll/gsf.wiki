# ArchiveFile.RolloverWaitHandle Property 
 

Gets wait handle used to synchronize roll-over access.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/2ssskfws" target="_blank">ManualResetEvent</a> RolloverWaitHandle { get; }
```

**VB**<br />
``` VB
Protected ReadOnly Property RolloverWaitHandle As <a href="http://msdn2.microsoft.com/en-us/library/2ssskfws" target="_blank">ManualResetEvent</a>
	Get
```

**C++**<br />
``` C++
protected:
property <a href="http://msdn2.microsoft.com/en-us/library/2ssskfws" target="_blank">ManualResetEvent</a>^ RolloverWaitHandle {
	<a href="http://msdn2.microsoft.com/en-us/library/2ssskfws" target="_blank">ManualResetEvent</a>^ get ();
}
```

**F#**<br />
``` F#
member RolloverWaitHandle : <a href="http://msdn2.microsoft.com/en-us/library/2ssskfws" target="_blank">ManualResetEvent</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_RolloverWaitHandle();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/2ssskfws" target="_blank">ManualResetEvent</a>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />