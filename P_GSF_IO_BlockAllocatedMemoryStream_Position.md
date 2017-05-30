# BlockAllocatedMemoryStream.Position Property 
 

Gets current stream position for this <a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream</a> instance.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> Position { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property Position As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> Position {
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> get () override;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> value) override;
}
```

**F#**<br />
``` F#
abstract Position : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> with get, set
override Position : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Position();
function set_Position(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>Seeking was attempted before the beginning of the stream.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The stream is closed.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />