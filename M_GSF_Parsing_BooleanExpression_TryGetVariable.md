# BooleanExpression.TryGetVariable Method 
 

Attempts to get the variable identified by the given identifier.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetVariable(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> identifier,
	out <a href="T_GSF_Parsing_BooleanExpression_Variable">BooleanExpression.Variable</a> variable
)
```

**VB**<br />
``` VB
Public Function TryGetVariable ( 
	identifier As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef variable As <a href="T_GSF_Parsing_BooleanExpression_Variable">BooleanExpression.Variable</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetVariable(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ identifier, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_Parsing_BooleanExpression_Variable">BooleanExpression.Variable</a>^% variable
)
```

**F#**<br />
``` F#
member TryGetVariable : 
        identifier : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        variable : <a href="T_GSF_Parsing_BooleanExpression_Variable">BooleanExpression.Variable</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryGetVariable(identifier, variable);
```


#### Parameters
&nbsp;<dl><dt>identifier</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The identifier used to refer to the variable.</dd><dt>variable</dt><dd>Type: <a href="T_GSF_Parsing_BooleanExpression_Variable">GSF.Parsing.BooleanExpression.Variable</a><br />The variable identified by the given identifier.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the variable is present in the expression; false otherwise.

## See Also


#### Reference
<a href="T_GSF_Parsing_BooleanExpression">BooleanExpression Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />