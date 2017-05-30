# BinaryCodedDecimal.Decode Method (UInt32)
 

Gets binary value from four-byte binary-coded decimal.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> Decode(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> bcd
)
```

**VB**<br />
``` VB
Public Shared Function Decode ( 
	bcd As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> Decode(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> bcd
)
```

**F#**<br />
``` F#
static member Decode : 
        bcd : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BinaryCodedDecimal.Decode = function(bcd);
```


#### Parameters
&nbsp;<dl><dt>bcd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Four-byte binary-coded decimal value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />Standard binary representation of binary-coded decimal value.

## See Also


#### Reference
<a href="T_GSF_BinaryCodedDecimal">BinaryCodedDecimal Class</a><br /><a href="Overload_GSF_BinaryCodedDecimal_Decode">Decode Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />