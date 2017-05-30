# EncryptSettingAttribute Class
 

Represents an attribute that determines if a property or field in a class derived from <a href="T_GSF_Configuration_CategorizedSettingsBase">CategorizedSettingsBase</a> or <a href="T_GSF_Configuration_AppSettingsBase">AppSettingsBase</a> should be encrypted when it is serialized to the configuration file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Configuration.EncryptSettingAttribute<br />
**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Property|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Field)]
public sealed class EncryptSettingAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Property Or <a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Field)>
Public NotInheritable Class EncryptSettingAttribute
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>::Property|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>::Field)]
public ref class EncryptSettingAttribute sealed : public <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Property|<a href="http://msdn2.microsoft.com/en-us/library/fa1240fs" target="_blank">AttributeTargets</a>.Field)>]
type EncryptSettingAttribute =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.EncryptSettingAttribute = function();

Type.createClass(
	'GSF.Configuration.EncryptSettingAttribute',
	<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>);
```

The EncryptSettingAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_EncryptSettingAttribute__ctor">EncryptSettingAttribute()</a></td><td>
Creates a new EncryptSettingAttribute; defaults to `<a href="P_GSF_Configuration_EncryptSettingAttribute_Encrypt">Encrypt</a> = true`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_EncryptSettingAttribute__ctor_1">EncryptSettingAttribute(Boolean)</a></td><td>
Creates a new EncryptSettingAttribute with the specified *encrypt* value.</td></tr></table>&nbsp;
<a href="#encryptsettingattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_EncryptSettingAttribute_Encrypt">Encrypt</a></td><td>
Gets or sets flag that determines if the property or field this EncryptSettingAttribute modifies should be encrypted when serialized to the configuration file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_EncryptSettingAttribute_PrivateKey">PrivateKey</a></td><td>
Gets or sets optional encryption key that will be used on a setting for added security.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sa1bf03e" target="_blank">TypeId</a></td><td>
When implemented in a derived class, gets a unique identifier for this <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr></table>&nbsp;
<a href="#encryptsettingattribute-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/09ds241w" target="_blank">Equals</a></td><td>
Returns a value that indicates whether this instance is equal to a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/365e1bxs" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tbkb5x6t" target="_blank">IsDefaultAttribute</a></td><td>
When overridden in a derived class, indicates whether the value of this instance is the default value for the derived class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wy7chz44" target="_blank">Match</a></td><td>
When overridden in a derived class, returns a value that indicates whether this instance equals a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#encryptsettingattribute-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#encryptsettingattribute-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />