# CachedFileStream.Position Property 
 

When overridden in a derived class, gets or sets the position within the current stream.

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


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />The current position within the stream.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>Methods were called after the stream was closed.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_CachedFileStream">CachedFileStream Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />