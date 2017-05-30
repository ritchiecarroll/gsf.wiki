# FtpDirectory.DirectoryScanException Event
 

Raised when there is an exception scanning a directory.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Net_Ftp_FtpExceptionBase">FtpExceptionBase</a>> DirectoryScanException
```

**VB**<br />
``` VB
Public Event DirectoryScanException As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_Net_Ftp_FtpExceptionBase">FtpExceptionBase</a>)
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Net_Ftp_FtpExceptionBase">FtpExceptionBase</a>^>^ DirectoryScanException {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Net_Ftp_FtpExceptionBase">FtpExceptionBase</a>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Net_Ftp_FtpExceptionBase">FtpExceptionBase</a>^>^ value);
}
```

**F#**<br />
``` F#
member DirectoryScanException : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_Net_Ftp_FtpExceptionBase">FtpExceptionBase</a>>,
    <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_DirectoryScanException(value);
function remove_DirectoryScanException(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_GSF_Net_Ftp_FtpExceptionBase">FtpExceptionBase</a>)

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />