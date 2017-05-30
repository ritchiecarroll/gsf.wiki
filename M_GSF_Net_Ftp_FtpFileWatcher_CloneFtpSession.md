# FtpFileWatcher.CloneFtpSession Method 
 

Clones FTP session used by file watcher so it can be used for other purposes.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Net_Ftp_FtpClient">FtpClient</a> CloneFtpSession()
```

**VB**<br />
``` VB
Public Overridable Function CloneFtpSession As <a href="T_GSF_Net_Ftp_FtpClient">FtpClient</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Net_Ftp_FtpClient">FtpClient</a>^ CloneFtpSession()
```

**F#**<br />
``` F#
abstract CloneFtpSession : unit -> <a href="T_GSF_Net_Ftp_FtpClient">FtpClient</a> 
override CloneFtpSession : unit -> <a href="T_GSF_Net_Ftp_FtpClient">FtpClient</a> 
```

**JavaScript**<br />
``` JavaScript
function CloneFtpSession();
```


#### Return Value
Type: <a href="T_GSF_Net_Ftp_FtpClient">FtpClient</a><br />New connected FTP session matching settings defined for FTP file watcher.

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpFileWatcher">FtpFileWatcher Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />