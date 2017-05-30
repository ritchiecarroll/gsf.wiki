# BlockAllocatedMemoryStream.Flush Method 
 

Overrides the <a href="http://msdn2.microsoft.com/en-us/library/ke2cwez4" target="_blank">Flush()</a> method so that no action is performed.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void Flush()
```

**VB**<br />
``` VB
Public Overrides Sub Flush
```

**C++**<br />
``` C++
public:
virtual void Flush() override
```

**F#**<br />
``` F#
abstract Flush : unit -> unit 
override Flush : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Flush();
```


## Remarks

This method overrides the <a href="http://msdn2.microsoft.com/en-us/library/ke2cwez4" target="_blank">Flush()</a> method.

Because any data written to a <a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream</a> object is written into RAM, this method is superfluous.


## See Also


#### Reference
<a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />