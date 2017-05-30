# GuidExtensions.ToLittleEndianGuid Method (Byte[])
 

Reads a Guid in Little Endian byte order.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> ToLittleEndianGuid(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer
)
```

**VB**<br />
``` VB
Public Shared Function ToLittleEndianGuid ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> ToLittleEndianGuid(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer
)
```

**F#**<br />
``` F#
static member ToLittleEndianGuid : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.GuidExtensions.ToLittleEndianGuid = function(buffer);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />where to read the <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />\[Missing <returns> documentation for "M:GSF.GuidExtensions.ToLittleEndianGuid(System.Byte[])"\]

## See Also


#### Reference
<a href="T_GSF_GuidExtensions">GuidExtensions Class</a><br /><a href="Overload_GSF_GuidExtensions_ToLittleEndianGuid">ToLittleEndianGuid Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />