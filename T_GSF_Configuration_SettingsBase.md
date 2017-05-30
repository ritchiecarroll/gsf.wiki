# SettingsBase Class
 

Represents the base class for application settings that are synchronized with its configuration file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Configuration.SettingsBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Configuration_AppSettingsBase">GSF.Configuration.AppSettingsBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Configuration_CategorizedSettingsBase">GSF.Configuration.CategorizedSettingsBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Configuration_IniSettingsBase">GSF.Configuration.IniSettingsBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Configuration_RegistrySettingsBase">GSF.Configuration.RegistrySettingsBase</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public abstract class SettingsBase : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>, <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public MustInherit Class SettingsBase
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>), 
	<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
public ref class SettingsBase abstract : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>, <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
type SettingsBase =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.SettingsBase = function();

Type.createClass(
	'GSF.Configuration.SettingsBase',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>);
```

The SettingsBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase__ctor">SettingsBase</a></td><td>
Creates a new instance of the SettingsBase class for the application's configuration file.</td></tr></table>&nbsp;
<a href="#settingsbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_SettingsBase_Culture">Culture</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> to use for the conversion of setting values to and from <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_SettingsBase_Item">Item</a></td><td>
Gets or sets the value of the specified field or property.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Configuration_SettingsBase_MemberAccessBindingFlags">MemberAccessBindingFlags</a></td><td>
Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> used to access fields and properties of derived class.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_SettingsBase_RequireSerializeSettingAttribute">RequireSerializeSettingAttribute</a></td><td>
Gets or sets flag that determines if <a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a> is required to exist before a field or property is serialized to the configuration file; defaults to False.</td></tr></table>&nbsp;
<a href="#settingsbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_CreateSetting">CreateSetting</a></td><td>
Implementor should create setting in configuration file (or other location).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_CreateValue">CreateValue</a></td><td>
Adds a setting to the application's configuration file, if it doesn't already exist.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_DeriveDefaultValue">DeriveDefaultValue</a></td><td>
Attempts to get best default value for given member.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_Configuration_CategorizedSettingsBase">CategorizedSettingsBase</a> object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_Configuration_CategorizedSettingsBase">CategorizedSettingsBase</a> object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_ExecuteActionForFields">ExecuteActionForFields</a></td><td>
Executes specified action over all public derived class member fields.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_ExecuteActionForProperties">ExecuteActionForProperties</a></td><td>
Executes specified action over all public derived class properties.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_Configuration_CategorizedSettingsBase">CategorizedSettingsBase</a> object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetAttributeValue__2">GetAttributeValue(TAttribute, TValue)</a></td><td>
Attempts to find specified attribute and return specified value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetDefaultValue">GetDefaultValue</a></td><td>
Gets the default value specified by <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>, if any, applied to the specified field or property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetEncryptKey">GetEncryptKey</a></td><td>
Gets the optional private encryption key specified by <a href="T_GSF_Configuration_EncryptSettingAttribute">EncryptSettingAttribute</a>, if any, applied to the specified field or property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetEncryptStatus">GetEncryptStatus</a></td><td>
Gets the encryption status specified by <a href="T_GSF_Configuration_EncryptSettingAttribute">EncryptSettingAttribute</a>, if any, applied to the specified field or property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator based on <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> elements that iterates over the field and property names of this class that are targeted for serialization to the configuration file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetSettingName">GetSettingName</a></td><td>
Gets setting name to use for specified field or property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetValue">GetValue(String, Type)</a></td><td>
Gets the application's configuration file setting converted to the given type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetValue__1">GetValue(T)(String)</a></td><td>
Gets the application's configuration file setting converted to the given type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_GetValue__1_1">GetValue(T)(String, T)</a></td><td>
Copies the specified application setting into the given value.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_Initialize">Initialize</a></td><td>
Initializes configuration settings from derived class fields or properties.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_Load">Load</a></td><td>
Loads configuration file into setting fields.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_PersistSettings">PersistSettings</a></td><td>
Implementor should persist any pending changes to configuration file (or other location).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_RestoreDefaultSettings">RestoreDefaultSettings</a></td><td>
Restores the default settings of the configuration file.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_RetrieveSetting">RetrieveSetting</a></td><td>
Implementor should retrieve setting from configuration file (or other location).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_Save">Save</a></td><td>
Saves setting fields into configuration file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_SettingsBase_SetValue">SetValue</a></td><td>
Copies the given value into the specified application setting.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_SettingsBase_StoreSetting">StoreSetting</a></td><td>
Implementor should store setting to configuration file (or other location).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#settingsbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_AllParallel__1">AllParallel(String)</a></td><td>
Determines whether all elements of a sequence satisfy a condition with each item being tested in parallel.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_DistinctBy__2">DistinctBy(String, TKey)</a></td><td>
Returns only the elements whose keys are distinct.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Majority__1">Majority(String)(Boolean, IEqualityComparer(String))</a></td><td>Overloaded.  
Returns the majority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Majority__1_1">Majority(String)(String, Boolean, IEqualityComparer(String))</a></td><td>Overloaded.  
Returns the majority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MajorityBy__2">MajorityBy(String, TKey)(Func(String, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the majority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MajorityBy__2_1">MajorityBy(String, TKey)(String, Func(String, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the majority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Max__1_1">Max(String)(Func(String, String, Int32))</a></td><td>Overloaded.  
Returns the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Max__1">Max(String)(IComparer(String))</a></td><td>Overloaded.  
Returns the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MaxBy__2">MaxBy(String, TKey)</a></td><td>
Selects the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Median__1">Median(String)</a></td><td>
Gets the median item(s) from an enumeration, i.e., one return item for odd lengths, two for even lengths.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Min__1_1">Min(String)(Func(String, String, Int32))</a></td><td>Overloaded.  
Returns the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Min__1">Min(String)(IComparer(String))</a></td><td>Overloaded.  
Returns the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinBy__2">MinBy(String, TKey)</a></td><td>
Selects the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Minority__1">Minority(String)(Boolean, IEqualityComparer(String))</a></td><td>Overloaded.  
Returns the minority value in the collection, or default type value if no item represents the minority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Minority__1_1">Minority(String)(String, Boolean, IEqualityComparer(String))</a></td><td>Overloaded.  
Returns the minority value in the collection, or *defaultValue* if no item represents the minority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinorityBy__2">MinorityBy(String, TKey)(Func(String, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the minority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinorityBy__2_1">MinorityBy(String, TKey)(String, Func(String, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the minority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1">ToDelimitedString(String)()</a></td><td>Overloaded.  
Converts an enumeration to a string, using the default delimiter ("|") that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_1">ToDelimitedString(String)(Char)</a></td><td>Overloaded.  
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_2">ToDelimitedString(String)(String)</a></td><td>Overloaded.  
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToPagedList__1">ToPagedList(String)</a></td><td>
Gets a <a href="T_GSF_Collections_PagedList_1">PagedList(T)</a> to paginate *source* enumeration for a given *page* and specified *pageSize*.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr></table>&nbsp;
<a href="#settingsbase-class">Back to Top</a>

## Remarks
In order to make custom types serializable for the configuration file, implement a <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a> for the type.<br /> See <a href="http://msdn.microsoft.com/en-us/library/ayybcxe5.aspx">MSDN</a> for details.

## See Also


#### Reference
<a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />