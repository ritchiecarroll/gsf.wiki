# FtpClient.FileTransferProgress Event
 

Raised as file transfer is progressing.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a>>, <a href="T_GSF_Net_Ftp_TransferDirection">TransferDirection</a>>> FileTransferProgress
```

**VB**<br />
``` VB
Public Event FileTransferProgress As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>), <a href="T_GSF_Net_Ftp_TransferDirection">TransferDirection</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>>^, <a href="T_GSF_Net_Ftp_TransferDirection">TransferDirection</a>>^>^ FileTransferProgress {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>>^, <a href="T_GSF_Net_Ftp_TransferDirection">TransferDirection</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>>^, <a href="T_GSF_Net_Ftp_TransferDirection">TransferDirection</a>>^>^ value);
}
```

**F#**<br />
``` F#
member FileTransferProgress : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a>>, <a href="T_GSF_Net_Ftp_TransferDirection">TransferDirection</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a>>, <a href="T_GSF_Net_Ftp_TransferDirection">TransferDirection</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_FileTransferProgress(value);
function remove_FileTransferProgress(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>), <a href="T_GSF_Net_Ftp_TransferDirection">TransferDirection</a>))

## Remarks
<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is current file transfer progress, <a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is file transfer direction.

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpClient">FtpClient Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />