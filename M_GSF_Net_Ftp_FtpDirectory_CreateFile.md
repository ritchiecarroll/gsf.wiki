# FtpDirectory.CreateFile Method 
 

Creates a new zero-length remote file in directory.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a> CreateFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> newFileName
)
```

**VB**<br />
``` VB
Public Function CreateFile ( 
	newFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>^ CreateFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ newFileName
)
```

**F#**<br />
``` F#
member CreateFile : 
        newFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a> 

```

**JavaScript**<br />
``` JavaScript
function CreateFile(newFileName);
```


#### Parameters
&nbsp;<dl><dt>newFileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />New remote file name.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a><br />File reference to new zero-length remote file.

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />