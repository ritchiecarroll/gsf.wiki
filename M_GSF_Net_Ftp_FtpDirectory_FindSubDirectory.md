# FtpDirectory.FindSubDirectory Method 
 

Finds matching subdirectory name in directory.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory</a> FindSubDirectory(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> dirName
)
```

**VB**<br />
``` VB
Public Function FindSubDirectory ( 
	dirName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory</a>^ FindSubDirectory(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ dirName
)
```

**F#**<br />
``` F#
member FindSubDirectory : 
        dirName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory</a> 

```

**JavaScript**<br />
``` JavaScript
function FindSubDirectory(dirName);
```


#### Parameters
&nbsp;<dl><dt>dirName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Subdirectory name to find in directory.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory</a><br />Subdirectory reference, if found, otherwise null if subdirectory is not found.

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />