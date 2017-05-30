# FtpDirectory.DirectoryListLineScan Event
 

Raised when new directory line is scanned.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> DirectoryListLineScan
```

**VB**<br />
``` VB
Public Event DirectoryListLineScan As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ DirectoryListLineScan {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ value);
}
```

**F#**<br />
``` F#
member DirectoryListLineScan : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>,
    <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_DirectoryListLineScan(value);
function remove_DirectoryListLineScan(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpDirectory">FtpDirectory Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />