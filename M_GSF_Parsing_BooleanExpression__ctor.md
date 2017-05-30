# BooleanExpression Constructor (String)
 

Creates a new instance of the <a href="T_GSF_Parsing_BooleanExpression">BooleanExpression</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public BooleanExpression(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> expressionText
)
```

**VB**<br />
``` VB
Public Sub New ( 
	expressionText As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
BooleanExpression(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ expressionText
)
```

**F#**<br />
``` F#
new : 
        expressionText : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> BooleanExpression
```

**JavaScript**<br />
``` JavaScript
GSF.Parsing.BooleanExpression = function(expressionText);
```


#### Parameters
&nbsp;<dl><dt>expressionText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The expression text to be parsed as a boolean expression.</dd></dl>

## Remarks
The default comparer for identifiers is <a href="http://msdn2.microsoft.com/en-us/library/k13t5kxe" target="_blank">OrdinalIgnoreCase</a>.

## See Also


#### Reference
<a href="T_GSF_Parsing_BooleanExpression">BooleanExpression Class</a><br /><a href="Overload_GSF_Parsing_BooleanExpression__ctor">BooleanExpression Overload</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />