# FtpDirectory.CreateFileStream Method 
 

Creates a new data stream for remote file in directory.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Net_Ftp_FtpOutputDataStream">FtpOutputDataStream</a> CreateFileStream(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> newFileName
)
```

**VB**<br />
``` VB
Public Function CreateFileStream ( 
	newFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Net_Ftp_FtpOutputDataStream">FtpOutputDataStream</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Net_Ftp_FtpOutputDataStream">FtpOutputDataStream</a>^ CreateFileStream(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ newFileName
)
```

**F#**<br />
``` F#
member CreateFileStream : 
        newFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Net_Ftp_FtpOutputDataStream">FtpOutputDataStream</a> 

```

**JavaScript**<br />
``` JavaScript
function CreateFileStream(newFileName);
```


#### Parameters
&nbsp;<dl><dt>newFileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />New remote file name.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Net_Ftp_FtpOutputDataStream">FtpOutputDataStream</a><br />Output data stream for new remote file.

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />