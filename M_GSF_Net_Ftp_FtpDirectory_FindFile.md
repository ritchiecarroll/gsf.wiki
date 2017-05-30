# FtpDirectory.FindFile Method 
 

Finds matching file name in directory.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a> FindFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fileName
)
```

**VB**<br />
``` VB
Public Function FindFile ( 
	fileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>^ FindFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fileName
)
```

**F#**<br />
``` F#
member FindFile : 
        fileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a> 

```

**JavaScript**<br />
``` JavaScript
function FindFile(fileName);
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />FileName to find in directory.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a><br />File reference, if found, otherwise null if file is not found.

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />