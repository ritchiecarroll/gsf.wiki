# CategorizedSettingsBase Class
 

Represents the base class for application settings that are synchronized with a categorized section in a configuration file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Configuration_SettingsBase">GSF.Configuration.SettingsBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Configuration.CategorizedSettingsBase<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Configuration_CategorizedSettingsBase_2">GSF.Configuration.CategorizedSettingsBase(TValueExpressionAttribute, TCategorizedSettings)</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class CategorizedSettingsBase : <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>
```

**VB**<br />
``` VB
Public MustInherit Class CategorizedSettingsBase
	Inherits <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>
```

**C++**<br />
``` C++
public ref class CategorizedSettingsBase abstract : public <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type CategorizedSettingsBase =  
    class
        inherit <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.CategorizedSettingsBase = function();

Type.createClass(
	'GSF.Configuration.CategorizedSettingsBase',
	<a href="T_GSF_Configuration_SettingsBase">GSF.Configuration.SettingsBase</a>);
```

The CategorizedSettingsBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsBase__ctor_1">CategorizedSettingsBase(String)</a></td><td>
Creates a new instance of the CategorizedSettingsBase class for the application's configuration file.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsBase__ctor_2">CategorizedSettingsBase(String, Boolean, Boolean)</a></td><td>
Creates a new instance of the CategorizedSettingsBase class for the application's configuration file.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsBase__ctor">CategorizedSettingsBase(ConfigurationFile, String, Boolean, Boolean, Boolean)</a></td><td>
Creates a new instance of the CategorizedSettingsBase class for the application's configuration file.</td></tr></table>&nbsp;
<a href="#categorizedsettingsbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_CategorizedSettingsBase_CategoryName">CategoryName</a></td><td>
Gets or sets default category name of section used to access settings in configuration file.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Configuration_CategorizedSettingsBase_ConfigFile">ConfigFile</a></td><td>
Gets or sets reference to working configuration file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_SettingsBase_Culture">Culture</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> to use for the conversion of setting values to and from <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_SettingsBase_Item">Item</a></td><td>
Gets or sets the value of the specified field or property.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Configuration_SettingsBase_MemberAccessBindingFlags">MemberAccessBindingFlags</a></td><td>
Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> used to access fields and properties of derived class.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_SettingsBase_RequireSerializeSettingAttribute">RequireSerializeSettingAttribute</a></td><td>
Gets or sets flag that determines if <a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a> is required to exist before a field or property is serialized to the configuration file; defaults to False.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_CategorizedSettingsBase_UseCategoryAttributes">UseCategoryAttributes</a></td><td>
Gets or sets value that determines whether a <a href="http://msdn2.microsoft.com/en-us/library/w0ee2hf1" target="_blank">CategoryAttribute</a> applied to a field or property will be used for the category name.</td></tr></table>&nbsp;
<a href="#categorizedsettingsbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsBase_CreateSetting">CreateSetting</a></td><td>
Create setting in configuration file if it doesn't already exist. This method is for internal use.
 (Overrides <a href="M_GSF_Configuration_SettingsBase_CreateSetting">SettingsBase.CreateSetting(String, String, String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_CreateValue">CreateValue</a></td><td>
Adds a setting to the application's configuration file, if it doesn't already exist.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_DeriveDefaultValue">DeriveDefaultValue</a></td><td>
Attempts to get best default value for given member.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the CategorizedSettingsBase object.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the CategorizedSettingsBase object and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_ExecuteActionForFields">ExecuteActionForFields</a></td><td>
Executes specified action over all public derived class member fields.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_ExecuteActionForProperties">ExecuteActionForProperties</a></td><td>
Executes specified action over all public derived class properties.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the CategorizedSettingsBase object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetAttributeValue__2">GetAttributeValue(TAttribute, TValue)</a></td><td>
Attempts to find specified attribute and return specified value.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetDefaultValue">GetDefaultValue</a></td><td>
Gets the default value specified by <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>, if any, applied to the specified field or property.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetEncryptKey">GetEncryptKey</a></td><td>
Gets the optional private encryption key specified by <a href="T_GSF_Configuration_EncryptSettingAttribute">EncryptSettingAttribute</a>, if any, applied to the specified field or property.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetEncryptStatus">GetEncryptStatus</a></td><td>
Gets the encryption status specified by <a href="T_GSF_Configuration_EncryptSettingAttribute">EncryptSettingAttribute</a>, if any, applied to the specified field or property.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator based on <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> elements that iterates over the field and property names of this class that are targeted for serialization to the configuration file.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsBase_GetFieldCategoryName">GetFieldCategoryName</a></td><td>
Gets the category name to use for the specified field or property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsBase_GetFieldDescription">GetFieldDescription</a></td><td>
Gets the description specified by <a href="http://msdn2.microsoft.com/en-us/library/xwb66ftt" target="_blank">DescriptionAttribute</a>, if any, applied to the specified field or property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsBase_GetFieldSettingScope">GetFieldSettingScope</a></td><td>
Gets the <a href="T_GSF_Configuration_SettingScope">SettingScope</a> specified by <a href="http://msdn2.microsoft.com/en-us/library/zz7y4375" target="_blank">UserScopedSettingAttribute</a>, if any, applied to the specified field or property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetSettingName">GetSettingName</a></td><td>
Gets setting name to use for specified field or property.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetValue">GetValue(String, Type)</a></td><td>
Gets the application's configuration file setting converted to the given type.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetValue__1">GetValue(T)(String)</a></td><td>
Gets the application's configuration file setting converted to the given type.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetValue__1_1">GetValue(T)(String, T)</a></td><td>
Copies the specified application setting into the given value.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_Initialize">Initialize</a></td><td>
Initializes configuration settings from derived class fields or properties.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_Load">Load</a></td><td>
Loads configuration file into setting fields.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsBase_PersistSettings">PersistSettings</a></td><td>
Persist any pending changes to configuration file. This method is for internal use.
 (Overrides <a href="M_GSF_Configuration_SettingsBase_PersistSettings">SettingsBase.PersistSettings()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_RestoreDefaultSettings">RestoreDefaultSettings</a></td><td>
Restores the default settings of the configuration file.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsBase_RetrieveSetting">RetrieveSetting</a></td><td>
Retrieves setting from configuration file. This method is for internal use.
 (Overrides <a href="M_GSF_Configuration_SettingsBase_RetrieveSetting">SettingsBase.RetrieveSetting(String, String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_Save">Save</a></td><td>
Saves setting fields into configuration file.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_SetValue">SetValue</a></td><td>
Copies the given value into the specified application setting.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_CategorizedSettingsBase_StoreSetting">StoreSetting</a></td><td>
Stores setting to configuration file. This method is for internal use.
 (Overrides <a href="M_GSF_Configuration_SettingsBase_StoreSetting">SettingsBase.StoreSetting(String, String, String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#categorizedsettingsbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#categorizedsettingsbase-class">Back to Top</a>

## Remarks

In order to make custom types serializable for the configuration file, implement a <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a> for the type.<br /> See <a href="http://msdn.microsoft.com/en-us/library/ayybcxe5.aspx">MSDN</a> for details.


## Examples
Here is an example class derived from CategorizedSettingsBase that automatically serializes its fields and properties to the configuration file. 
```
public enum MyEnum
 {
     One,
     Two,
     Three
 }

 public class MySettings : CategorizedSettingsBase
 {
     // Private property fields (private fields will not be serialized)
     private double m_doubleVal;

     // Public settings fields
     public bool BoolVal = true;
     public int IntVal = 1;
     public float FloatVal = 3.14F;
     public string StrVal = "This is a test...";
     public MyEnum EnumVal = MyEnum.Three;

     [SettingName("UserOptions"), EncryptSetting()]
     public string Password = "default";

     // Mark this field to not be serialized to configuration file...
     [SerializeSetting(false)]
     public decimal DecimalVal;

     public MySettings()
         : base("GeneralSettings") {}

     [Category("OtherSettings"), Description("My double value setting description."), DefaultValue(1.159D)]
     public double DoubleVal
     {
         get
         {
             return m_doubleVal;
         }
         set
         {
             m_doubleVal = value;
         }
     }

     [SerializeSetting(false)]
     public bool DontSerializeMe { get; set; }
 }
```


## See Also


#### Reference
<a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />