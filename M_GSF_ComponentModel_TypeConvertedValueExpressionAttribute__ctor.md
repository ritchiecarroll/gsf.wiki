# TypeConvertedValueExpressionAttribute Constructor 
 

Creates a new <a href="T_GSF_ComponentModel_TypeConvertedValueExpressionAttribute">TypeConvertedValueExpressionAttribute</a>

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TypeConvertedValueExpressionAttribute(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> expression,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> returnType = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	expression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional returnType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> = Nothing
)
```

**C++**<br />
``` C++
public:
TypeConvertedValueExpressionAttribute(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ expression, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ returnType = nullptr
)
```

**F#**<br />
``` F#
new : 
        expression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?returnType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> 
(* Defaults:
        let _returnType = defaultArg returnType null
*)
-> TypeConvertedValueExpressionAttribute
```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.TypeConvertedValueExpressionAttribute = function(expression, returnType);
```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />C# expression that will evaluate to the type converted property value.</dd><dt>returnType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Return type for specified C# *expression*; defaults to `null` to auto-derive the *expression* return type by pre-parsing expression.</dd></dl>

## Remarks
When the *returnType* is known in advance, it is optimal to provide it.

## See Also


#### Reference
<a href="T_GSF_ComponentModel_TypeConvertedValueExpressionAttribute">TypeConvertedValueExpressionAttribute Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />