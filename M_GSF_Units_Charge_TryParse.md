# Charge.TryParse Method (String, Charge)
 

Converts the string representation of a number to its <a href="T_GSF_Units_Charge">Charge</a> equivalent. A return value indicates whether the conversion succeeded or failed.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> s,
	out <a href="T_GSF_Units_Charge">Charge</a> result
)
```

**VB**<br />
``` VB
Public Shared Function TryParse ( 
	s As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef result As <a href="T_GSF_Units_Charge">Charge</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ s, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_Units_Charge">Charge</a>% result
)
```

**F#**<br />
``` F#
static member TryParse : 
        s : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        result : <a href="T_GSF_Units_Charge">Charge</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.Charge.TryParse = function(s, result);
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing a number to convert.</dd><dt>result</dt><dd>Type: <a href="T_GSF_Units_Charge">GSF.Units.Charge</a><br />When this method returns, contains the <a href="T_GSF_Units_Charge">Charge</a> value equivalent to the number contained in s, if the conversion succeeded, or zero if the conversion failed. The conversion fails if the s paracoulomb is null, is not of the correct format, or represents a number less than <a href="F_GSF_Units_Charge_MinValue">MinValue</a> or greater than <a href="F_GSF_Units_Charge_MaxValue">MaxValue</a>. This paracoulomb is passed uninitialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if s was converted successfully; otherwise, false.

## See Also


#### Reference
<a href="T_GSF_Units_Charge">Charge Structure</a><br /><a href="Overload_GSF_Units_Charge_TryParse">TryParse Overload</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />