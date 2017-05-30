# ValueExpressionParser(*T*).UpdateProperties Method 
 

Generates a delegate that will update an instance of type *T* assigning values from <a href="T_GSF_ComponentModel_TypeConvertedValueExpressionAttribute">TypeConvertedValueExpressionAttribute</a> instances that are declared on the type *T* properties to the property values. Target *T* instance is accepted as the parameter to the returned delegate <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T> UpdateProperties(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>> properties = null,
	TypeRegistry typeRegistry = null
)
```

**VB**<br />
``` VB
Public Shared Function UpdateProperties ( 
	Optional properties As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>) = Nothing,
	Optional typeRegistry As TypeRegistry = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of T)
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T>^ UpdateProperties(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>^>^ properties = nullptr, 
	TypeRegistry^ typeRegistry = nullptr
)
```

**F#**<br />
``` F#
static member UpdateProperties : 
        ?properties : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>> * 
        ?typeRegistry : TypeRegistry 
(* Defaults:
        let _properties = defaultArg properties null
        let _typeRegistry = defaultArg typeRegistry null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><'T> 

```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.ValueExpressionParser.UpdateProperties = function(properties, typeRegistry);
```


#### Parameters
&nbsp;<dl><dt>properties (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>)<br />Specific properties to target, or `null` to target all properties.</dd><dt>typeRegistry (Optional)</dt><dd>Type: TypeRegistry<br />Type registry to use when parsing <a href="T_GSF_ComponentModel_TypeConvertedValueExpressionAttribute">TypeConvertedValueExpressionAttribute</a> instances, or `null` to use <a href="P_GSF_ComponentModel_ValueExpressionParser_DefaultTypeRegistry">DefaultTypeRegistry</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="T_GSF_ComponentModel_ValueExpressionParser_1">*T*</a>)<br />Generated delegate that will update *T* instances with update expression values applied.

## Remarks

This function is useful for generating a delegate to a compiled function that will update objects of type *T* where properties of the type of have been decorated with <a href="T_GSF_ComponentModel_TypeConvertedValueExpressionAttribute">TypeConvertedValueExpressionAttribute</a> attributes. The updated object will automatically have applied any defined update values as specified by the encountered attributes.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>This function will assign evaluated expression values to properties in an existing model.</td></tr></table>&nbsp;
This method is the inverse call for <a href="M_GSF_ComponentModel_ValueExpressionParser_1_UpdateExpressions">UpdateExpressions(IEnumerable(PropertyInfo), TypeRegistry)</a>. Internally the method simply calls <a href="M_GSF_ComponentModel_ValueExpressionParser_1_UpdateInstanceForType__1">UpdateInstanceForType(TValueExpressionAttribute)(IEnumerable(PropertyInfo), TypeRegistry)</a> for type <a href="T_GSF_ComponentModel_TypeConvertedValueExpressionAttribute">TypeConvertedValueExpressionAttribute</a>.


## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser(T) Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />