# FtpDirectory.BeginGetFile Method (String, String)
 

Starts asynchronous remote file download from directory using alternate local filename.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void BeginGetFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> localFile,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> remoteFile
)
```

**VB**<br />
``` VB
Public Sub BeginGetFile ( 
	localFile As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	remoteFile As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
void BeginGetFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ localFile, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ remoteFile
)
```

**F#**<br />
``` F#
member BeginGetFile : 
        localFile : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        remoteFile : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function BeginGetFile(localFile, remoteFile);
```


#### Parameters
&nbsp;<dl><dt>localFile</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Local filename to use for download.</dd><dt>remoteFile</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Remote filename to download.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory Class</a><br /><a href="Overload_GSF_Net_Ftp_FtpDirectory_BeginGetFile">BeginGetFile Overload</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />