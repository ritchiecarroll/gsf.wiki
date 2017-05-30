# TypeConvertedValueExpressionAttribute.GetExpressionUpdateValue Method 
 

Gets the modeled property based value used to update the <a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_Expression">Expression</a>.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetExpressionUpdateValue(
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> property
)
```

**VB**<br />
``` VB
Public Overrides Function GetExpressionUpdateValue ( 
	property As <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetExpressionUpdateValue(
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>^ property
) override
```

**F#**<br />
``` F#
abstract GetExpressionUpdateValue : 
        property : <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
override GetExpressionUpdateValue : 
        property : <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function GetExpressionUpdateValue(property);
```


#### Parameters
&nbsp;<dl><dt>property</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">System.Reflection.PropertyInfo</a><br />Property from which attribute was derived.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Expression based on source property.

#### Implements
<a href="M_GSF_ComponentModel_IValueExpressionAttribute_GetExpressionUpdateValue">IValueExpressionAttribute.GetExpressionUpdateValue(PropertyInfo)</a><br />

## Remarks
The expression update value is typically used to assign modeled property values back to expressions allowing synchronization of a model with an external source, e.g., a user interface element. For example: 
```
[TypeConvertedValueExpression("Form.maskedTextBoxMessageInterval.Text", typeof(string))]
public int MessageInterval { get; set; }
```
 Would generate an update expression of "Common.TypeConvertToString(Instance.MessageInterval)" which would be executed as part of an overall expression that looked like `Form.maskedTextBoxMessageInterval.Text = Common.TypeConvertToString(Instance.MessageInterval)` when called from <a href="M_GSF_ComponentModel_ValueExpressionParser_1_UpdateExpressions">UpdateExpressions(IEnumerable(PropertyInfo), TypeRegistry)</a>.

## See Also


#### Reference
<a href="T_GSF_ComponentModel_TypeConvertedValueExpressionAttribute">TypeConvertedValueExpressionAttribute Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />