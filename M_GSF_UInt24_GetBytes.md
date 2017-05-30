# UInt24.GetBytes Method 
 

Returns the UInt24 value as an array of three bytes.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] GetBytes()
```

**VB**<br />
``` VB
Public Function GetBytes As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ GetBytes()
```

**F#**<br />
``` F#
member GetBytes : unit -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 

```

**JavaScript**<br />
``` JavaScript
function GetBytes();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />An array of bytes with length 3.

## Remarks

You can use this function in-lieu of a System.BitConverter.GetBytes function.

Bytes will be returned in endian order of currently executing process architecture (little-endian on Intel platforms).


## See Also


#### Reference
<a href="T_GSF_UInt24">UInt24 Structure</a><br /><a href="Overload_GSF_UInt24_GetBytes">GetBytes Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />