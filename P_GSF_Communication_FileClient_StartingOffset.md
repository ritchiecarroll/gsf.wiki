# FileClient.StartingOffset Property 
 

Gets or sets the starting point relative to the beginning of the file from where the data is to be received (read).

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(0)]
public <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> StartingOffset { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(0)>
Public Property StartingOffset As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(0)]
property <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> StartingOffset {
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(0)>]
member StartingOffset : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_StartingOffset();
function set_StartingOffset(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not a positive number.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Communication_FileClient">FileClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />