# FtpFile.GetInputStream Method (Int64)
 

Gets FTP input stream for file at given offset.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Net_Ftp_FtpInputDataStream">FtpInputDataStream</a> GetInputStream(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> offset
)
```

**VB**<br />
``` VB
Public Function GetInputStream ( 
	offset As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
) As <a href="T_GSF_Net_Ftp_FtpInputDataStream">FtpInputDataStream</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Net_Ftp_FtpInputDataStream">FtpInputDataStream</a>^ GetInputStream(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> offset
)
```

**F#**<br />
``` F#
member GetInputStream : 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> <a href="T_GSF_Net_Ftp_FtpInputDataStream">FtpInputDataStream</a> 

```

**JavaScript**<br />
``` JavaScript
function GetInputStream(offset);
```


#### Parameters
&nbsp;<dl><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Offset into stream to start.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Net_Ftp_FtpInputDataStream">FtpInputDataStream</a><br />FTP input stream for file.

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpFile">FtpFile Class</a><br /><a href="Overload_GSF_Net_Ftp_FtpFile_GetInputStream">GetInputStream Overload</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />