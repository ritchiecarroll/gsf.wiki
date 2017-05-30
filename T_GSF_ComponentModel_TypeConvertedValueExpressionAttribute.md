# TypeConvertedValueExpressionAttribute Class
 

Defines a C# expression attribute that when evaluated will type convert its value for a property.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">GSF.ComponentModel.ValueExpressionAttributeBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.ComponentModel.TypeConvertedValueExpressionAttribute<br />
**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Property)]
public sealed class TypeConvertedValueExpressionAttribute : <a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Property)>
Public NotInheritable Class TypeConvertedValueExpressionAttribute
	Inherits <a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>::Property)]
public ref class TypeConvertedValueExpressionAttribute sealed : public <a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase</a>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Property)>]
type TypeConvertedValueExpressionAttribute =  
    class
        inherit <a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.TypeConvertedValueExpressionAttribute = function();

Type.createClass(
	'GSF.ComponentModel.TypeConvertedValueExpressionAttribute',
	<a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">GSF.ComponentModel.ValueExpressionAttributeBase</a>);
```

The TypeConvertedValueExpressionAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComponentModel_TypeConvertedValueExpressionAttribute__ctor">TypeConvertedValueExpressionAttribute</a></td><td>
Creates a new TypeConvertedValueExpressionAttribute</td></tr></table>&nbsp;
<a href="#typeconvertedvalueexpressionattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_Cached">Cached</a></td><td>
Gets or sets value that determines if value should be cached after first evaluation. Defaults to `false`.
 (Inherited from <a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_EvaluationOrder">EvaluationOrder</a></td><td>
Gets or sets the numeric evaluation order for this expression. Defaults to zero.
 (Inherited from <a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_Expression">Expression</a></td><td>
Gets C# expression that will evaluate to the desired value.
 (Inherited from <a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComponentModel_TypeConvertedValueExpressionAttribute_ReturnType">ReturnType</a></td><td>
Gets the return <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> for this <a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_Expression">Expression</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sa1bf03e" target="_blank">TypeId</a></td><td>
When implemented in a derived class, gets a unique identifier for this <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_TypeRegistry">TypeRegistry</a></td><td>
Gets or sets any TypeRegistry to use if the attribute <a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_Expression">Expression</a> needs to be pre-parsed.
 (Inherited from <a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase</a>.)</td></tr></table>&nbsp;
<a href="#typeconvertedvalueexpressionattribute-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/09ds241w" target="_blank">Equals</a></td><td>
Returns a value that indicates whether this instance is equal to a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComponentModel_TypeConvertedValueExpressionAttribute_GetExpressionUpdateValue">GetExpressionUpdateValue</a></td><td>
Gets the modeled property based value used to update the <a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_Expression">Expression</a>.
 (Overrides <a href="M_GSF_ComponentModel_ValueExpressionAttributeBase_GetExpressionUpdateValue">ValueExpressionAttributeBase.GetExpressionUpdateValue(PropertyInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/365e1bxs" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComponentModel_TypeConvertedValueExpressionAttribute_GetPropertyUpdateValue">GetPropertyUpdateValue</a></td><td>
Gets the <a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_Expression">Expression</a> based value used to update a modeled property.
 (Overrides <a href="M_GSF_ComponentModel_ValueExpressionAttributeBase_GetPropertyUpdateValue">ValueExpressionAttributeBase.GetPropertyUpdateValue(PropertyInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tbkb5x6t" target="_blank">IsDefaultAttribute</a></td><td>
When overridden in a derived class, indicates whether the value of this instance is the default value for the derived class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wy7chz44" target="_blank">Match</a></td><td>
When overridden in a derived class, returns a value that indicates whether this instance equals a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#typeconvertedvalueexpressionattribute-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#typeconvertedvalueexpressionattribute-class">Back to Top</a>

## Remarks
This attribute is typically used when synchronizing modeled values to an external sources, e.g., user interface elements.

## See Also


#### Reference
<a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />