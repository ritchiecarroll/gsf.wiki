# LogFile.FileSize Property 
 

Gets or sets the size of the <a href="T_GSF_IO_LogFile">LogFile</a> in MB.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(3)]
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> FileSize { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(3)>
Public Property FileSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(3)]
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> FileSize {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(3)>]
member FileSize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_FileSize();
function set_FileSize(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>The value being assigned outside the <a href="F_GSF_IO_LogFile_MinFileSize">MinFileSize</a> and <a href="F_GSF_IO_LogFile_MaxFileSize">MaxFileSize</a> range.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_LogFile">LogFile Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />