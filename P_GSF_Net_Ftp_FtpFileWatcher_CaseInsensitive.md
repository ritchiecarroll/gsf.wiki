# FtpFileWatcher.CaseInsensitive Property 
 

Gets or sets FTP case sensitivity of file and directory names.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(true)]
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(false)]
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CaseInsensitive { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(true)>
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(false)>
Public Property CaseInsensitive As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(true)]
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(false)]
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CaseInsensitive {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(true)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(false)>]
member CaseInsensitive : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_CaseInsensitive();
function set_CaseInsensitive(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
Set to true to not be case sensitive with FTP file and directory names.

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpFileWatcher">FtpFileWatcher Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />