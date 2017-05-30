# BinaryCodedDecimal.Encode Method (Byte)
 

Gets binary-coded decimal from binary value.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> Encode(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> value
)
```

**VB**<br />
``` VB
Public Shared Function Encode ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> Encode(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> value
)
```

**F#**<br />
``` F#
static member Encode : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BinaryCodedDecimal.Encode = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />Binary value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />Binary-coded decimal representation of standard binary value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>A binary-coded decimal has a maximum value of 99 for a single byte.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_BinaryCodedDecimal">BinaryCodedDecimal Class</a><br /><a href="Overload_GSF_BinaryCodedDecimal_Encode">Encode Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />