# Encoding7Bit.ReadUInt32 Method (Func(Byte))
 

Reads a 7-bit encoded uint.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> ReadUInt32(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>> stream
)
```

**VB**<br />
``` VB
Public Shared Function ReadUInt32 ( 
	stream As <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> ReadUInt32(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ stream
)
```

**F#**<br />
``` F#
static member ReadUInt32 : 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>> -> <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Encoding7Bit.ReadUInt32 = function(stream);
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>)<br />A delegate where to read the next byte</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />the value

## See Also


#### Reference
<a href="T_GSF_Encoding7Bit">Encoding7Bit Class</a><br /><a href="Overload_GSF_Encoding7Bit_ReadUInt32">ReadUInt32 Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />