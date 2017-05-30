# BlockAllocatedMemoryStream.CanWrite Property 
 

Gets a value that indicates whether the <a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream</a> object supports writing.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CanWrite { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property CanWrite As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CanWrite {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () override;
}
```

**F#**<br />
``` F#
abstract CanWrite : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override CanWrite : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_CanWrite();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
This is always `true`.

## See Also


#### Reference
<a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />