# NativeBinaryValue Constructor (Byte[])
 

Creates a new binary value, ordered in the endianness of the OS, from the given byte array.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public NativeBinaryValue(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer
)
```

**VB**<br />
``` VB
Public Sub New ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
)
```

**C++**<br />
``` C++
public:
NativeBinaryValue(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer
)
```

**F#**<br />
``` F#
new : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> NativeBinaryValue
```

**JavaScript**<br />
``` JavaScript
GSF.NativeBinaryValue = function(buffer);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The buffer which contains the binary representation of the value.</dd></dl>

## Remarks
This constructor assumes a type code of Empty to represent "undefined".

## See Also


#### Reference
<a href="T_GSF_NativeBinaryValue">NativeBinaryValue Class</a><br /><a href="Overload_GSF_NativeBinaryValue__ctor">NativeBinaryValue Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />