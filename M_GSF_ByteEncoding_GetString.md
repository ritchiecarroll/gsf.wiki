# ByteEncoding.GetString Method (Byte[])
 

Encodes given buffer into a user presentable representation.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetString(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] bytes
)
```

**VB**<br />
``` VB
Public Overridable Function GetString ( 
	bytes As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetString(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ bytes
)
```

**F#**<br />
``` F#
abstract GetString : 
        bytes : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
override GetString : 
        bytes : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function GetString(bytes);
```


#### Parameters
&nbsp;<dl><dt>bytes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Bytes to encode.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />String representation of byte array.

## See Also


#### Reference
<a href="T_GSF_ByteEncoding">ByteEncoding Class</a><br /><a href="Overload_GSF_ByteEncoding_GetString">GetString Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />