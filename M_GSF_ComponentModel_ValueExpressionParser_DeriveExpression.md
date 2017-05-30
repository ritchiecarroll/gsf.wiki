# ValueExpressionParser.DeriveExpression Method 
 

Derives an expression based on *member* info with any `this` keywords properly referencing <a href="P_GSF_ComponentModel_ValueExpressionScopeBase_1_Instance">Instance</a> value.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> DeriveExpression(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> expression,
	<a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> valueExpressionAttribute,
	<a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> member,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> typeName
)
```

**VB**<br />
``` VB
Public Shared Function DeriveExpression ( 
	expression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	valueExpressionAttribute As <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a>,
	member As <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>,
	typeName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ DeriveExpression(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ expression, 
	<a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a>^ valueExpressionAttribute, 
	<a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>^ member, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ typeName
)
```

**F#**<br />
``` F#
static member DeriveExpression : 
        expression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        valueExpressionAttribute : <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> * 
        member : <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> * 
        typeName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.ValueExpressionParser.DeriveExpression = function(expression, valueExpressionAttribute, member, typeName);
```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Expression to derive, typically from <a href="M_GSF_ComponentModel_IValueExpressionAttribute_GetPropertyUpdateValue">GetPropertyUpdateValue(PropertyInfo)</a> or <a href="M_GSF_ComponentModel_IValueExpressionAttribute_GetExpressionUpdateValue">GetExpressionUpdateValue(PropertyInfo)</a>.</dd><dt>valueExpressionAttribute</dt><dd>Type: <a href="T_GSF_ComponentModel_IValueExpressionAttribute">GSF.ComponentModel.IValueExpressionAttribute</a><br />Associated <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> instance.</dd><dt>member</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">System.Reflection.MemberInfo</a><br />Associated <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> instance, typically target property for *valueExpressionAttribute*.</dd><dt>typeName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Modeled type name, e.g., typeof<T>.FullName.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Derived expression with any `this` keywords properly referencing <a href="P_GSF_ComponentModel_ValueExpressionScopeBase_1_Instance">Instance</a> value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_GSF_ComponentModel_EvaluationOrderException">EvaluationOrderException</a></td><td>Specified *expression* references the `this` keyword and must specify a positive <a href="P_GSF_ComponentModel_IValueExpressionAttribute_EvaluationOrder">EvaluationOrder</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Parameter *expression* cannot be `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionParser">ValueExpressionParser Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />