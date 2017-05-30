# CategorizedSettingsElement Class
 

Represents a settings entry in the config file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">System.Configuration.ConfigurationElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Configuration.CategorizedSettingsElement<br />
**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class CategorizedSettingsElement : <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>
```

**VB**<br />
``` VB
Public Class CategorizedSettingsElement
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>
```

**C++**<br />
``` C++
public ref class CategorizedSettingsElement : public <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>
```

**F#**<br />
``` F#
type CategorizedSettingsElement =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.CategorizedSettingsElement = function();

Type.createClass(
	'GSF.Configuration.CategorizedSettingsElement',
	<a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>);
```

The CategorizedSettingsElement type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_CategorizedSettingsElement_Category">Category</a></td><td>
Gets or sets the <a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection</a> to which this CategorizedSettingsElement belongs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd412601" target="_blank">CurrentConfiguration</a></td><td>
Gets a reference to the top-level <a href="http://msdn2.microsoft.com/en-us/library/s7kc101z" target="_blank">Configuration</a> instance that represents the configuration hierarchy that the current <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> instance belongs to.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_CategorizedSettingsElement_Description">Description</a></td><td>
Gets or sets the description of the setting.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134142" target="_blank">ElementInformation</a></td><td>
Gets an <a href="http://msdn2.microsoft.com/en-us/library/ms134413" target="_blank">ElementInformation</a> object that contains the non-customizable information and functionality of the <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134143" target="_blank">ElementProperty</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/ms134174" target="_blank">ConfigurationElementProperty</a> object that represents the <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> object itself.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_CategorizedSettingsElement_Encrypted">Encrypted</a></td><td>
Gets or sets a boolean value that indicates whether the setting value is to be encrypted.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134144" target="_blank">EvaluationContext</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/ms134368" target="_blank">ContextInformation</a> object for the <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh136640" target="_blank">HasContext</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/dd412601" target="_blank">CurrentConfiguration</a> property is null.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es150ftc" target="_blank">Item(ConfigurationProperty)</a></td><td>
Gets or sets a property or attribute of this configuration element.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c8693ks1" target="_blank">Item(String)</a></td><td>
Gets or sets a property, attribute, or child element of this configuration element.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134146" target="_blank">LockAllAttributesExcept</a></td><td>
Gets the collection of locked attributes.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134147" target="_blank">LockAllElementsExcept</a></td><td>
Gets the collection of locked elements.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134148" target="_blank">LockAttributes</a></td><td>
Gets the collection of locked attributes
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134149" target="_blank">LockElements</a></td><td>
Gets the collection of locked elements.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134150" target="_blank">LockItem</a></td><td>
Gets or sets a value indicating whether the element is locked.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_CategorizedSettingsElement_Name">Name</a></td><td>
Gets or sets the identifier of the setting.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3kx8tt8d" target="_blank">Properties</a></td><td>
Gets the collection of properties.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_CategorizedSettingsElement_Scope">Scope</a></td><td>
Gets or sets the <a href="T_GSF_Configuration_SettingScope">SettingScope</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_CategorizedSettingsElement_SerializedValue">SerializedValue</a></td><td>
Gets value that will actually be serialized to the configuration file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_CategorizedSettingsElement_Value">Value</a></td><td>
Gets or sets the value of the setting.</td></tr></table>&nbsp;
<a href="#categorizedsettingselement-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134126" target="_blank">DeserializeElement</a></td><td>
Reads XML from the configuration file.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cy9e8hzc" target="_blank">Equals</a></td><td>
Compares the current <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> instance to the specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/x2t3yh5a" target="_blank">GetHashCode</a></td><td>
Gets a unique value representing the current <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd642109" target="_blank">GetTransformedAssemblyString</a></td><td>
Returns the transformed version of the specified assembly name.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd642039" target="_blank">GetTransformedTypeString</a></td><td>
Returns the transformed version of the specified type name.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134128" target="_blank">Init</a></td><td>
Sets the <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> object to its initial state.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9kaww10k" target="_blank">InitializeDefault</a></td><td>
Used to initialize a default set of values for the <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cc19b3s9" target="_blank">IsModified</a></td><td>
Indicates whether this configuration element has been modified since it was last saved or loaded, when implemented in a derived class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134129" target="_blank">IsReadOnly</a></td><td>
Gets a value indicating whether the <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> object is read-only.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134130" target="_blank">ListErrors</a></td><td>
Adds the invalid-property errors in this <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> object, and in all subelements, to the passed list.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134131" target="_blank">OnDeserializeUnrecognizedAttribute</a></td><td>
Gets a value indicating whether an unknown attribute is encountered during deserialization.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134132" target="_blank">OnDeserializeUnrecognizedElement</a></td><td>
Gets a value indicating whether an unknown element is encountered during deserialization.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134133" target="_blank">OnRequiredPropertyNotFound</a></td><td>
Throws an exception when a required property is not found.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134134" target="_blank">PostDeserialize</a></td><td>
Called after deserialization.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134135" target="_blank">PreSerialize</a></td><td>
Called before serialization.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134136" target="_blank">Reset</a></td><td>
Resets the internal state of the <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> object, including the locks and the properties collections.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/47ezy87t" target="_blank">ResetModified</a></td><td>
Resets the value of the <a href="http://msdn2.microsoft.com/en-us/library/cc19b3s9" target="_blank">IsModified()</a> method to false when implemented in a derived class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134137" target="_blank">SerializeElement</a></td><td>
Writes the contents of this configuration element to the configuration file when implemented in a derived class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yxcx3y27" target="_blank">SerializeToXmlElement</a></td><td>
Writes the outer tags of this configuration element to the configuration file when implemented in a derived class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_SetCryptoKey">SetCryptoKey</a></td><td>
Sets the key to be used for encrypting and decrypting the <a href="P_GSF_Configuration_CategorizedSettingsElement_Value">Value</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms224426" target="_blank">SetPropertyValue</a></td><td>
Sets a property to the specified value.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms134139" target="_blank">SetReadOnly</a></td><td>
Sets the <a href="http://msdn2.microsoft.com/en-us/library/ms134129" target="_blank">IsReadOnly()</a> property for the <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> object and all subelements.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms224427" target="_blank">Unmerge</a></td><td>
Modifies the <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> object to remove all values that should not be saved.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_Update">Update(Object)</a></td><td>
Updates setting information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_Update_1">Update(Object, String)</a></td><td>
Updates setting information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_Update_2">Update(Object, String, Boolean)</a></td><td>
Updates setting information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_Update_3">Update(Object, String, Boolean, SettingScope)</a></td><td>
Updates setting information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAs__1">ValueAs(T)()</a></td><td>
Gets the setting value as the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAs__1_1">ValueAs(T)(T)</a></td><td>
Gets the setting value as the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsBoolean">ValueAsBoolean()</a></td><td>
Gets the setting value as a boolean.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsBoolean_1">ValueAsBoolean(Boolean)</a></td><td>
Gets the setting value as a boolean.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsByte">ValueAsByte()</a></td><td>
Gets the setting value as a byte.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsByte_1">ValueAsByte(Byte)</a></td><td>
Gets the setting value as a byte.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsChar">ValueAsChar()</a></td><td>
Gets the setting value as a char.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsChar_1">ValueAsChar(Char)</a></td><td>
Gets the setting value as a char.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsDateTime">ValueAsDateTime()</a></td><td>
Gets the setting value as DateTime.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsDateTime_1">ValueAsDateTime(DateTime)</a></td><td>
Gets the setting value as DateTime.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsDecimal">ValueAsDecimal()</a></td><td>
Gets the setting value as a decimal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsDecimal_1">ValueAsDecimal(Decimal)</a></td><td>
Gets the setting value as a decimal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsDouble">ValueAsDouble()</a></td><td>
Gets the setting value as a double.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsDouble_1">ValueAsDouble(Double)</a></td><td>
Gets the setting value as a double.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsInt16">ValueAsInt16()</a></td><td>
Gets the setting value as a short.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsInt16_1">ValueAsInt16(Int16)</a></td><td>
Gets the setting value as a short.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsInt32">ValueAsInt32()</a></td><td>
Gets the setting value as an int.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsInt32_1">ValueAsInt32(Int32)</a></td><td>
Gets the setting value as an int.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsInt64">ValueAsInt64()</a></td><td>
Gets the setting value as a long.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsInt64_1">ValueAsInt64(Int64)</a></td><td>
Gets the setting value as a long.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsSByte">ValueAsSByte()</a></td><td>
Gets the setting value as a signed byte.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsSByte_1">ValueAsSByte(SByte)</a></td><td>
Gets the setting value as a signed byte.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsSingle">ValueAsSingle()</a></td><td>
Gets the setting value as a float.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsSingle_1">ValueAsSingle(Single)</a></td><td>
Gets the setting value as a float.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsString">ValueAsString()</a></td><td>
Gets the setting value as a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsString_1">ValueAsString(String)</a></td><td>
Gets the setting value as a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsUInt16">ValueAsUInt16()</a></td><td>
Gets the setting value as an unsigned short.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsUInt16_1">ValueAsUInt16(UInt16)</a></td><td>
Gets the setting value as an unsigned short.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsUInt32">ValueAsUInt32()</a></td><td>
Gets the setting value as an unsigned int.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsUInt32_1">ValueAsUInt32(UInt32)</a></td><td>
Gets the setting value as an unsigned int.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsUInt64">ValueAsUInt64()</a></td><td>
Gets the setting value as an unsigned long.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsElement_ValueAsUInt64_1">ValueAsUInt64(UInt64)</a></td><td>
Gets the setting value as an unsigned long.</td></tr></table>&nbsp;
<a href="#categorizedsettingselement-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Configuration_CategorizedSettingsElement_DefaultDescription">DefaultDescription</a></td><td>
Specifies the default value for the <a href="P_GSF_Configuration_CategorizedSettingsElement_Description">Description</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Configuration_CategorizedSettingsElement_DefaultEncrypted">DefaultEncrypted</a></td><td>
Specifies the default value for the <a href="P_GSF_Configuration_CategorizedSettingsElement_Encrypted">Encrypted</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Configuration_CategorizedSettingsElement_DefaultScope">DefaultScope</a></td><td>
Specifies the default value for the <a href="P_GSF_Configuration_CategorizedSettingsElement_Scope">Scope</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Configuration_CategorizedSettingsElement_DefaultValue">DefaultValue</a></td><td>
Specifies the default value for the <a href="P_GSF_Configuration_CategorizedSettingsElement_Value">Value</a> property.</td></tr></table>&nbsp;
<a href="#categorizedsettingselement-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#categorizedsettingselement-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />