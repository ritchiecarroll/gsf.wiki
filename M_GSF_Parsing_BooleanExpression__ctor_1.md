# BooleanExpression Constructor (String, IEqualityComparer(String))
 

Creates a new instance of the <a href="T_GSF_Parsing_BooleanExpression">BooleanExpression</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public BooleanExpression(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> expressionText,
	<a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> identifierComparer
)
```

**VB**<br />
``` VB
Public Sub New ( 
	expressionText As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	identifierComparer As <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
)
```

**C++**<br />
``` C++
public:
BooleanExpression(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ expressionText, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ identifierComparer
)
```

**F#**<br />
``` F#
new : 
        expressionText : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        identifierComparer : <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> -> BooleanExpression
```

**JavaScript**<br />
``` JavaScript
GSF.Parsing.BooleanExpression = function(expressionText, identifierComparer);
```


#### Parameters
&nbsp;<dl><dt>expressionText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The expression text to be parsed as a boolean expression.</dd><dt>identifierComparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Comparer used to compare identifiers.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Parsing_BooleanExpression">BooleanExpression Class</a><br /><a href="Overload_GSF_Parsing_BooleanExpression__ctor">BooleanExpression Overload</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />