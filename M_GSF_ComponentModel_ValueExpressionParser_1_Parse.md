# ValueExpressionParser(*T*).Parse Method 
 

Parses the expression with the provided parameter expression *scope* and optional *typeRegistry*.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">Expression</a> scope,
	TypeRegistry typeRegistry = null,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isCall = false
)
```

**VB**<br />
``` VB
Public Sub Parse ( 
	scope As <a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">Expression</a>,
	Optional typeRegistry As TypeRegistry = Nothing,
	Optional isCall As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
void Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">Expression</a>^ scope, 
	TypeRegistry^ typeRegistry = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isCall = false
)
```

**F#**<br />
``` F#
member Parse : 
        scope : <a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">Expression</a> * 
        ?typeRegistry : TypeRegistry * 
        ?isCall : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _typeRegistry = defaultArg typeRegistry null
        let _isCall = defaultArg isCall false
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function Parse(scope, typeRegistry, isCall);
```


#### Parameters
&nbsp;<dl><dt>scope</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">System.Linq.Expressions.Expression</a><br />Parameter expression used to provide context to parsed instances.</dd><dt>typeRegistry (Optional)</dt><dd>Type: TypeRegistry<br />Type registry to use when parsing <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> instances, or `null` to use <a href="P_GSF_ComponentModel_ValueExpressionParser_DefaultTypeRegistry">DefaultTypeRegistry</a>.</dd><dt>isCall (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if parsing an action; otherwise, `false` for a function.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser(T) Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />