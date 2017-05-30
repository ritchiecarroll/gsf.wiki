# FtpClient.FileTransferNotification Event
 

Raised when ansynchronous file transfer process has completed (success or failure).

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpAsyncResult">FtpAsyncResult</a>>> FileTransferNotification
```

**VB**<br />
``` VB
Public Event FileTransferNotification As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_Net_Ftp_FtpAsyncResult">FtpAsyncResult</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpAsyncResult">FtpAsyncResult</a>^>^>^ FileTransferNotification {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpAsyncResult">FtpAsyncResult</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpAsyncResult">FtpAsyncResult</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member FileTransferNotification : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpAsyncResult">FtpAsyncResult</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpAsyncResult">FtpAsyncResult</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_FileTransferNotification(value);
function remove_FileTransferNotification(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Net_Ftp_FtpAsyncResult">FtpAsyncResult</a>))

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is result of asynchronous FTP transfer process.

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpClient">FtpClient Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />