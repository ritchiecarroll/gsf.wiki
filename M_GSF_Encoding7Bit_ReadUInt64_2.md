# Encoding7Bit.ReadUInt64 Method (Func(Byte))
 

Reads a 7-bit encoded uint.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> ReadUInt64(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>> stream
)
```

**VB**<br />
``` VB
Public Shared Function ReadUInt64 ( 
	stream As <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ULong</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> ReadUInt64(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ stream
)
```

**F#**<br />
``` F#
static member ReadUInt64 : 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>> -> <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">uint64</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Encoding7Bit.ReadUInt64 = function(stream);
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>)<br />A delegate where to read the next byte</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a><br />the value

## See Also


#### Reference
<a href="T_GSF_Encoding7Bit">Encoding7Bit Class</a><br /><a href="Overload_GSF_Encoding7Bit_ReadUInt64">ReadUInt64 Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />