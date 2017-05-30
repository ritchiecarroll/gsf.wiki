# FileClient.FileOpenMode Property 
 

Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> value to be used when opening the file.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a>.OpenOrCreate)]
public <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> FileOpenMode { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a>.OpenOrCreate)>
Public Property FileOpenMode As <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a>::OpenOrCreate)]
property <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> FileOpenMode {
	<a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a>.OpenOrCreate)>]
member FileOpenMode : <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_FileOpenMode();
function set_FileOpenMode(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6b40c5ay" target="_blank">FileMode</a>

## See Also


#### Reference
<a href="T_GSF_Communication_FileClient">FileClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />