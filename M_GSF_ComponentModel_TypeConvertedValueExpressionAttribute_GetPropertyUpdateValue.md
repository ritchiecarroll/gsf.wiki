# TypeConvertedValueExpressionAttribute.GetPropertyUpdateValue Method 
 

Gets the <a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_Expression">Expression</a> based value used to update a modeled property.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetPropertyUpdateValue(
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> property
)
```

**VB**<br />
``` VB
Public Overrides Function GetPropertyUpdateValue ( 
	property As <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetPropertyUpdateValue(
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>^ property
) override
```

**F#**<br />
``` F#
abstract GetPropertyUpdateValue : 
        property : <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
override GetPropertyUpdateValue : 
        property : <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function GetPropertyUpdateValue(property);
```


#### Parameters
&nbsp;<dl><dt>property</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">System.Reflection.PropertyInfo</a><br />Property from which attribute was derived.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Expression based on source property.

#### Implements
<a href="M_GSF_ComponentModel_IValueExpressionAttribute_GetPropertyUpdateValue">IValueExpressionAttribute.GetPropertyUpdateValue(PropertyInfo)</a><br />

## Remarks
The property update value is typically used to assign expression values to a modeled type. For example: 
```
[TypeConvertedValueExpression("Form.maskedTextBoxMessageInterval.Text", typeof(string))]
public int MessageInterval { get; set; }
```
 Would generate an expression of "Common.TypeConvertFromString(Form.maskedTextBoxMessageInterval.Text, typeof(int))" which would be executed as part of an overall expression that looked like `Instance.MessageInterval = Common.TypeConvertFromString(Form.maskedTextBoxMessageInterval.Text, typeof(int))` when called from <a href="M_GSF_ComponentModel_ValueExpressionParser_1_UpdateProperties">UpdateProperties(IEnumerable(PropertyInfo), TypeRegistry)</a>.

## See Also


#### Reference
<a href="T_GSF_ComponentModel_TypeConvertedValueExpressionAttribute">TypeConvertedValueExpressionAttribute Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />