# FileClient.FileShareMode Property 
 

Gets or set the <a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a> value to be used when opening the file.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a>.ReadWrite)]
public <a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a> FileShareMode { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a>.ReadWrite)>
Public Property FileShareMode As <a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a>::ReadWrite)]
property <a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a> FileShareMode {
	<a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a>.ReadWrite)>]
member FileShareMode : <a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_FileShareMode();
function set_FileShareMode(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1f1h9xds" target="_blank">FileShare</a>

## See Also


#### Reference
<a href="T_GSF_Communication_FileClient">FileClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />