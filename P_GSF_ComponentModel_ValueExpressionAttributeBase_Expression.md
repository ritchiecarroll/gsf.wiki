# ValueExpressionAttributeBase.Expression Property 
 

Gets C# expression that will evaluate to the desired value.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> Expression { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Expression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ Expression {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract Expression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get
override Expression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_Expression();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

#### Implements
<a href="P_GSF_ComponentModel_IValueExpressionAttribute_Expression">IValueExpressionAttribute.Expression</a><br />

## Remarks
Use the <a href="M_GSF_ComponentModel_ValueExpressionAttributeBase_GetPropertyUpdateValue">GetPropertyUpdateValue(PropertyInfo)</a> method to get a per-property based value for use with the <a href="T_GSF_ComponentModel_ValueExpressionParser">ValueExpressionParser</a>. Use <a href="M_GSF_ComponentModel_ValueExpressionParser_DeriveExpression">DeriveExpression(String, IValueExpressionAttribute, MemberInfo, String)</a> to automatically replace any `this` keywords with `Instance` so as to properly reference the modeled <a href="P_GSF_ComponentModel_ValueExpressionScopeBase_1_Instance">Instance</a>.

## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />