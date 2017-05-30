# FtpFileWatcher.FileAdded Event
 

Raised when new file is added to monitored FTP directory.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>>> FileAdded
```

**VB**<br />
``` VB
Public Event FileAdded As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>^>^>^ FileAdded {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member FileAdded : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_FileAdded(value);
function remove_FileAdded(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Net_Ftp_FtpFile">FtpFile</a>))

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is reference to newly added file.

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpFileWatcher">FtpFileWatcher Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />