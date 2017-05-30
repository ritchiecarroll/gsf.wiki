# ValueExpressionParser(*T*).UpdateExpressionsForType(*TValueExpressionAttribute*) Method (IEnumerable(PropertyInfo), TypeRegistry)
 

Generates a delegate that will execute expression assignments on an instance of type *T* where expressions are *TValueExpressionAttribute* instances that are declared on the type *T* properties. Target *T* instance is accepted as the parameter to the returned delegate <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T> UpdateExpressionsForType<TValueExpressionAttribute>(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>> properties = null,
	TypeRegistry typeRegistry = null
)
where TValueExpressionAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>, <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a>

```

**VB**<br />
``` VB
Public Shared Function UpdateExpressionsForType(Of TValueExpressionAttribute As {<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>, <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a>}) ( 
	Optional properties As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>) = Nothing,
	Optional typeRegistry As TypeRegistry = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of T)
```

**C++**<br />
``` C++
public:
generic<typename TValueExpressionAttribute>
where TValueExpressionAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>, <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a>
static <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T>^ UpdateExpressionsForType(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>^>^ properties = nullptr, 
	TypeRegistry^ typeRegistry = nullptr
)
```

**F#**<br />
``` F#
static member UpdateExpressionsForType : 
        ?properties : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>> * 
        ?typeRegistry : TypeRegistry 
(* Defaults:
        let _properties = defaultArg properties null
        let _typeRegistry = defaultArg typeRegistry null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><'T>  when 'TValueExpressionAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> and <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>properties (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>)<br />Specific properties to target, or `null` to target all properties.</dd><dt>typeRegistry (Optional)</dt><dd>Type: TypeRegistry<br />Type registry to use when parsing *TValueExpressionAttribute* instances, or `null` to use <a href="P_GSF_ComponentModel_ValueExpressionParser_DefaultTypeRegistry">DefaultTypeRegistry</a>.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TValueExpressionAttribute</dt><dd><a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> parameter type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="T_GSF_ComponentModel_ValueExpressionParser_1">*T*</a>)<br />Generated delegate that will execute expression assignments on *T* instances.

## Remarks
This function is useful for generating a delegate to a compiled function that will execute expression assignments on objects of type *T* where properties of the type of have been decorated with *TValueExpressionAttribute* attributes. Note that the expression in the *TValueExpressionAttribute* attribute is expected to evaluate to a property such that it can be assigned the target type *T* property value.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>This function will assign current modeled property values back to expressions, this is often useful when a model is being synchronized to an external source, e.g., user interface elements.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser(T) Class</a><br /><a href="Overload_GSF_ComponentModel_ValueExpressionParser_1_UpdateExpressionsForType">UpdateExpressionsForType Overload</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />