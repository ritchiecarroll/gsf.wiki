# BlockAllocatedMemoryStream.ReadFrom Method 
 

Reads specified number of bytes from source stream into this <a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream</a> starting at the current position.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ReadFrom(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> length
)
```

**VB**<br />
``` VB
Public Sub ReadFrom ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
)
```

**C++**<br />
``` C++
public:
void ReadFrom(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> length
)
```

**F#**<br />
``` F#
member ReadFrom : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ReadFrom(source, length);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The stream containing the data to copy</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The number of bytes to copy</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The stream is closed.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />