# FileClient.FileAccessMode Property 
 

Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> value to be used when opening the file.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a>.ReadWrite)]
public <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> FileAccessMode { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a>.ReadWrite)>
Public Property FileAccessMode As <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a>::ReadWrite)]
property <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> FileAccessMode {
	<a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a>.ReadWrite)>]
member FileAccessMode : <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_FileAccessMode();
function set_FileAccessMode(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>FileAccessMode is set to <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">ReadWrite</a> when <a href="P_GSF_Communication_FileClient_AutoRepeat">AutoRepeat</a> is enabled.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Communication_FileClient">FileClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />