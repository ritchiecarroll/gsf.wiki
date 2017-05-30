# ValueExpressionParser(*T*).ApplyDefaultsForType(*TValueExpressionAttribute*, *TExpressionScope*) Method (IEnumerable(PropertyInfo), TypeRegistry)
 

Generates a delegate that will update an instance of type *T* accepting a contextual <a href="T_GSF_ComponentModel_IValueExpressionScope_1">IValueExpressionScope(T)</a> object parameter applying any specified <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> or *TValueExpressionAttribute* instances that are declared on the type *T* properties. Target *T* instance needs to be assigned to the <a href="P_GSF_ComponentModel_IValueExpressionScope_1_Instance">Instance</a> property prior to call.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><TExpressionScope> ApplyDefaultsForType<TValueExpressionAttribute, TExpressionScope>(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>> properties = null,
	TypeRegistry typeRegistry = null
)
where TValueExpressionAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>, <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a>
where TExpressionScope : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_ComponentModel_IValueExpressionScope_1">IValueExpressionScope</a><T>

```

**VB**<br />
``` VB
Public Shared Function ApplyDefaultsForType(Of TValueExpressionAttribute As {<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>, <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a>}, TExpressionScope As {<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_ComponentModel_IValueExpressionScope_1">IValueExpressionScope</a>(Of T)}) ( 
	Optional properties As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>) = Nothing,
	Optional typeRegistry As TypeRegistry = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of TExpressionScope)
```

**C++**<br />
``` C++
public:
generic<typename TValueExpressionAttribute, typename TExpressionScope>
where TValueExpressionAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>, <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a>
where TExpressionScope : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_ComponentModel_IValueExpressionScope_1">IValueExpressionScope</a><T>
static <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><TExpressionScope>^ ApplyDefaultsForType(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>^>^ properties = nullptr, 
	TypeRegistry^ typeRegistry = nullptr
)
```

**F#**<br />
``` F#
static member ApplyDefaultsForType : 
        ?properties : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>> * 
        ?typeRegistry : TypeRegistry 
(* Defaults:
        let _properties = defaultArg properties null
        let _typeRegistry = defaultArg typeRegistry null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><'TExpressionScope>  when 'TValueExpressionAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> and <a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> when 'TExpressionScope : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> and <a href="T_GSF_ComponentModel_IValueExpressionScope_1">IValueExpressionScope</a><'T>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>properties (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>)<br />Specific properties to target, or `null` to target all properties.</dd><dt>typeRegistry (Optional)</dt><dd>Type: TypeRegistry<br />Type registry to use when parsing *TValueExpressionAttribute* instances, or `null` to use <a href="P_GSF_ComponentModel_ValueExpressionParser_DefaultTypeRegistry">DefaultTypeRegistry</a>.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TValueExpressionAttribute</dt><dd><a href="T_GSF_ComponentModel_IValueExpressionAttribute">IValueExpressionAttribute</a> parameter type.</dd><dt>TExpressionScope</dt><dd><a href="T_GSF_ComponentModel_IValueExpressionScope_1">IValueExpressionScope(T)</a> parameter type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(*TExpressionScope*)<br />Generated delegate that will update *T* instances with expression values applied.

## Remarks
This function is useful for generating a delegate to a compiled function that will update objects of type *T* where properties of the type of have been decorated with <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> or *TValueExpressionAttribute* attributes. The updated object will automatically have applied any defined default values as specified by the encountered attributes. The generated delegate takes a parameter to a contextual object useful for providing extra runtime data to *TValueExpressionAttribute* attributes; the parameter must be derived from <a href="T_GSF_ComponentModel_IValueExpressionScope_1">IValueExpressionScope(T)</a>. Any public fields, methods or properties defined in the derived class will be automatically accessible from the expressions declared in the *TValueExpressionAttribute* attributes. By default, the expressions will have access to the current *T* instance by referencing the `this` keyword, which is an alias to <a href="P_GSF_ComponentModel_IValueExpressionScope_1_Instance">Instance</a>.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>This function will assign evaluated expression values to properties in an existing model.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser(T) Class</a><br /><a href="Overload_GSF_ComponentModel_ValueExpressionParser_1_ApplyDefaultsForType">ApplyDefaultsForType Overload</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />