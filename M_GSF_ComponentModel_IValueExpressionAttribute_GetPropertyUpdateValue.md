# IValueExpressionAttribute.GetPropertyUpdateValue Method 
 

Gets the <a href="P_GSF_ComponentModel_IValueExpressionAttribute_Expression">Expression</a> based value used to update a modeled property.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetPropertyUpdateValue(
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> property
)
```

**VB**<br />
``` VB
Function GetPropertyUpdateValue ( 
	property As <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetPropertyUpdateValue(
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>^ property
)
```

**F#**<br />
``` F#
abstract GetPropertyUpdateValue : 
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

## Remarks

This function allows derived attribute implementations to adjust the expression based on property information, e.g., property type.

The property update value is typically used to assign expression values to a modeled type.

Default implementation should return `Expression`.


## See Also


#### Reference
<a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute Interface</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />