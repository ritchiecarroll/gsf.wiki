# PatternDecompressor.EmptyBuffer Method 
 

Clears out the data buffer so that subsequent calls to the Decompress methods do not use the data that was previously in the data buffer.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void EmptyBuffer()
```

**VB**<br />
``` VB
Public Sub EmptyBuffer
```

**C++**<br />
``` C++
public:
void EmptyBuffer()
```

**F#**<br />
``` F#
member EmptyBuffer : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function EmptyBuffer();
```


## Remarks
This method should not be called during normal operation, as data will be lost and the compressed stream will likely be corrupted. Only call this method if the stream has already been corrupted.

## See Also


#### Reference
<a href="T_GSF_IO_Compression_PatternDecompressor">PatternDecompressor Class</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />