# BooleanExpression.Item Property 
 

Gets the variable identified by the given identifier.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Parsing_BooleanExpression_Variable">BooleanExpression.Variable</a> this[
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> identifier
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	identifier As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Parsing_BooleanExpression_Variable">BooleanExpression.Variable</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Parsing_BooleanExpression_Variable">BooleanExpression.Variable</a>^ default[<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ identifier] {
	<a href="T_GSF_Parsing_BooleanExpression_Variable">BooleanExpression.Variable</a>^ get (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ identifier);
}
```

**F#**<br />
``` F#
member Item : <a href="T_GSF_Parsing_BooleanExpression_Variable">BooleanExpression.Variable</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_Item(identifier);

```


#### Parameters
&nbsp;<dl><dt>identifier</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The identifier used to refer to the variable.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Parsing_BooleanExpression_Variable">BooleanExpression.Variable</a><br />The variable identified by the given identifier.

## See Also


#### Reference
<a href="T_GSF_Parsing_BooleanExpression">BooleanExpression Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />