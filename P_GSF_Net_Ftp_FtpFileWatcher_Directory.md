# FtpFileWatcher.Directory Property 
 

Gets or sets name of FTP directory name to monitor. Leave blank to monitor initial FTP session directory.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(true)]
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>("")]
public virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> Directory { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(true)>
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>("")>
Public Overridable Property Directory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(true)]
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(L"")]
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ Directory {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(true)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>("")>]
abstract Directory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(true)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>("")>]
override Directory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Directory();
function set_Directory(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpFileWatcher">FtpFileWatcher Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />