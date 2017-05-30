# ByteEncoding.LittleEndianBinary Property 
 

Handles encoding and decoding of a byte buffer into a little-endian binary (i.e., 0 and 1's) based presentation format.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_ByteEncoding">ByteEncoding</a> LittleEndianBinary { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property LittleEndianBinary As <a href="T_GSF_ByteEncoding">ByteEncoding</a>
	Get
```

**C++**<br />
``` C++
public:
static property <a href="T_GSF_ByteEncoding">ByteEncoding</a>^ LittleEndianBinary {
	<a href="T_GSF_ByteEncoding">ByteEncoding</a>^ get ();
}
```

**F#**<br />
``` F#
static member LittleEndianBinary : <a href="T_GSF_ByteEncoding">ByteEncoding</a> with get

```

**JavaScript**<br />
``` JavaScript
GSF.ByteEncoding.get_LittleEndianBinary = function();

```


#### Property Value
Type: <a href="T_GSF_ByteEncoding">ByteEncoding</a>

## Remarks
Although endianness is typically used in the context of byte order (see <a href="T_GSF_EndianOrder">EndianOrder</a> to handle byte order swapping), this property allows you visualize "bits" in little-endian order, left-to-right. Note that bits are normally stored in the same order as their bytes.

## See Also


#### Reference
<a href="T_GSF_ByteEncoding">ByteEncoding Class</a><br /><a href="N_GSF">GSF Namespace</a><br />