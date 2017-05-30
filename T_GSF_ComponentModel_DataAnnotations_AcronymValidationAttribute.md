# AcronymValidationAttribute Class
 

Represents a <a href="http://msdn2.microsoft.com/en-us/library/cc679267" target="_blank">RegularExpressionAttribute</a> for validating Acronyms, i.e., expressions that consist only of upper case letters, numbers, '!', '-', '@', '#', '_' , '.' or '$'.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/cc679227" target="_blank">System.ComponentModel.DataAnnotations.ValidationAttribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/cc679267" target="_blank">System.ComponentModel.DataAnnotations.RegularExpressionAttribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.ComponentModel.DataAnnotations.AcronymValidationAttribute<br />
**Namespace:**&nbsp;<a href="N_GSF_ComponentModel_DataAnnotations">GSF.ComponentModel.DataAnnotations</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Property|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Field|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Parameter)]
public sealed class AcronymValidationAttribute : <a href="http://msdn2.microsoft.com/en-us/library/cc679267" target="_blank">RegularExpressionAttribute</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Property Or <a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Field Or <a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Parameter)>
Public NotInheritable Class AcronymValidationAttribute
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/cc679267" target="_blank">RegularExpressionAttribute</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>::Property|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>::Field|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>::Parameter)]
public ref class AcronymValidationAttribute sealed : public <a href="http://msdn2.microsoft.com/en-us/library/cc679267" target="_blank">RegularExpressionAttribute</a>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Property|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Field|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Parameter)>]
type AcronymValidationAttribute =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/cc679267" target="_blank">RegularExpressionAttribute</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.DataAnnotations.AcronymValidationAttribute = function();

Type.createClass(
	'GSF.ComponentModel.DataAnnotations.AcronymValidationAttribute',
	<a href="http://msdn2.microsoft.com/en-us/library/cc679267" target="_blank">RegularExpressionAttribute</a>);
```

The AcronymValidationAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComponentModel_DataAnnotations_AcronymValidationAttribute__ctor">AcronymValidationAttribute</a></td><td>
Creates a new AcronymValidationAttribute.</td></tr></table>&nbsp;
<a href="#acronymvalidationattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cc679194" target="_blank">ErrorMessage</a></td><td>
Gets or sets an error message to associate with a validation control if validation fails.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cc679227" target="_blank">ValidationAttribute</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cc679245" target="_blank">ErrorMessageResourceName</a></td><td>
Gets or sets the error message resource name to use in order to look up the <a href="http://msdn2.microsoft.com/en-us/library/cc679257" target="_blank">ErrorMessageResourceType</a> property value if validation fails.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cc679227" target="_blank">ValidationAttribute</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cc679257" target="_blank">ErrorMessageResourceType</a></td><td>
Gets or sets the resource type to use for error-message lookup if validation fails.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cc679227" target="_blank">ValidationAttribute</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cc679312" target="_blank">Pattern</a></td><td>
Gets the regular expression pattern.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cc679267" target="_blank">RegularExpressionAttribute</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh551518" target="_blank">RequiresValidationContext</a></td><td>
Gets a value that indicates whether the attribute requires validation context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cc679227" target="_blank">ValidationAttribute</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sa1bf03e" target="_blank">TypeId</a></td><td>
When implemented in a derived class, gets a unique identifier for this <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr></table>&nbsp;
<a href="#acronymvalidationattribute-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/09ds241w" target="_blank">Equals</a></td><td>
Returns a value that indicates whether this instance is equal to a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cc679299" target="_blank">FormatErrorMessage</a></td><td>
Formats the error message to display if the regular expression validation fails.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cc679267" target="_blank">RegularExpressionAttribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/365e1bxs" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd733031" target="_blank">GetValidationResult</a></td><td>
Checks whether the specified value is valid with respect to the current validation attribute.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cc679227" target="_blank">ValidationAttribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tbkb5x6t" target="_blank">IsDefaultAttribute</a></td><td>
When overridden in a derived class, indicates whether the value of this instance is the default value for the derived class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cc679288" target="_blank">IsValid</a></td><td>
Checks whether the value entered by the user matches the regular expression pattern.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cc679267" target="_blank">RegularExpressionAttribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wy7chz44" target="_blank">Match</a></td><td>
When overridden in a derived class, returns a value that indicates whether this instance equals a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cc679256" target="_blank">Validate(Object, String)</a></td><td>
Validates the specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cc679227" target="_blank">ValidationAttribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd411784" target="_blank">Validate(Object, ValidationContext)</a></td><td>
Validates the specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cc679227" target="_blank">ValidationAttribute</a>.)</td></tr></table>&nbsp;
<a href="#acronymvalidationattribute-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_ComponentModel_DataAnnotations_AcronymValidationAttribute_ValidationPattern">ValidationPattern</a></td><td>
Defines the regular expression pattern used to validate value.</td></tr></table>&nbsp;
<a href="#acronymvalidationattribute-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#acronymvalidationattribute-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ComponentModel_DataAnnotations">GSF.ComponentModel.DataAnnotations Namespace</a><br />