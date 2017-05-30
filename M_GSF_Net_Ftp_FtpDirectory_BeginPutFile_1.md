# FtpDirectory.BeginPutFile Method (String, String)
 

Starts asynchrnonous local file upload to directory using alternate name.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void BeginPutFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> localFile,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> remoteFile
)
```

**VB**<br />
``` VB
Public Sub BeginPutFile ( 
	localFile As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	remoteFile As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
void BeginPutFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ localFile, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ remoteFile
)
```

**F#**<br />
``` F#
member BeginPutFile : 
        localFile : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        remoteFile : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function BeginPutFile(localFile, remoteFile);
```


#### Parameters
&nbsp;<dl><dt>localFile</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Local file to upload.</dd><dt>remoteFile</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Remote filename to use for upload.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory Class</a><br /><a href="Overload_GSF_Net_Ftp_FtpDirectory_BeginPutFile">BeginPutFile Overload</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />