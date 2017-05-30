# BinaryCodedDecimal.Decode Method (UInt64)
 

Gets binary value from eight-byte binary-coded decimal.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> Decode(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> bcd
)
```

**VB**<br />
``` VB
Public Shared Function Decode ( 
	bcd As <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ULong</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ULong</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> Decode(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> bcd
)
```

**F#**<br />
``` F#
static member Decode : 
        bcd : <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">uint64</a> -> <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">uint64</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BinaryCodedDecimal.Decode = function(bcd);
```


#### Parameters
&nbsp;<dl><dt>bcd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />Eight-byte binary-coded decimal value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a><br />Standard binary representation of binary-coded decimal value.

## See Also


#### Reference
<a href="T_GSF_BinaryCodedDecimal">BinaryCodedDecimal Class</a><br /><a href="Overload_GSF_BinaryCodedDecimal_Decode">Decode Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />