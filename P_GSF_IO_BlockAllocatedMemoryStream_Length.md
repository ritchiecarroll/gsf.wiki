# BlockAllocatedMemoryStream.Length Property 
 

Gets current stream length for this <a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream</a> instance.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> Length { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property Length As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> Length {
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> get () override;
}
```

**F#**<br />
``` F#
abstract Length : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> with get
override Length : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_Length();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The stream is closed.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />