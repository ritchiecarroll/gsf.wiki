# ValueExpressionParser(*T*) Constructor (IValueExpressionAttribute, PropertyInfo)
 

Creates a new <a href="T_GSF_ComponentModel_ValueExpressionParser">ValueExpressionParser</a> from the specified *valueExpressionAttribute* and *property* parameters deriving the base expression value from <a href="M_GSF_ComponentModel_IValueExpressionAttribute_GetPropertyUpdateValue">GetPropertyUpdateValue(PropertyInfo)</a>.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ValueExpressionParser(
	<a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> valueExpressionAttribute,
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> property
)
```

**VB**<br />
``` VB
Public Sub New ( 
	valueExpressionAttribute As <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a>,
	property As <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>
)
```

**C++**<br />
``` C++
public:
ValueExpressionParser(
	<a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a>^ valueExpressionAttribute, 
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>^ property
)
```

**F#**<br />
``` F#
new : 
        valueExpressionAttribute : <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> * 
        property : <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> -> ValueExpressionParser
```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.ValueExpressionParser = function(valueExpressionAttribute, property);
```


#### Parameters
&nbsp;<dl><dt>valueExpressionAttribute</dt><dd>Type: <a href="T_GSF_ComponentModel_IValueExpressionAttribute">GSF.ComponentModel.IValueExpressionAttribute</a><br />Source <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> instance.</dd><dt>property</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">System.Reflection.PropertyInfo</a><br />Source <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> instance.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser(T) Class</a><br /><a href="Overload_GSF_ComponentModel_ValueExpressionParser_1__ctor">ValueExpressionParser(T) Overload</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />