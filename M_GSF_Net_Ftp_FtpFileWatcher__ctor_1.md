# FtpFileWatcher Constructor (Boolean, Boolean)
 

Constructs a new FTP file watcher using the specified settings.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public FtpFileWatcher(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> caseInsensitive,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> notifyOnComplete
)
```

**VB**<br />
``` VB
Public Sub New ( 
	caseInsensitive As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	notifyOnComplete As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
FtpFileWatcher(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> caseInsensitive, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> notifyOnComplete
)
```

**F#**<br />
``` F#
new : 
        caseInsensitive : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        notifyOnComplete : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> FtpFileWatcher
```

**JavaScript**<br />
``` JavaScript
GSF.Net.Ftp.FtpFileWatcher = function(caseInsensitive, notifyOnComplete);
```


#### Parameters
&nbsp;<dl><dt>caseInsensitive</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to true to not be case sensitive with FTP file and directory names.</dd><dt>notifyOnComplete</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to true to notify after file has completed uploading -or- set to false for immediate notification of new file.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpFileWatcher">FtpFileWatcher Class</a><br /><a href="Overload_GSF_Net_Ftp_FtpFileWatcher__ctor">FtpFileWatcher Overload</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />