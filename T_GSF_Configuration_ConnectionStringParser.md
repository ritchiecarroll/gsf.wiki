# ConnectionStringParser Class
 

Parses connection strings based on a settings object whose properties are annotated with the <a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Configuration.ConnectionStringParser<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Configuration_ConnectionStringParser_1">GSF.Configuration.ConnectionStringParser(TParameterAttribute)</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ConnectionStringParser
```

**VB**<br />
``` VB
Public Class ConnectionStringParser
```

**C++**<br />
``` C++
public ref class ConnectionStringParser
```

**F#**<br />
``` F#
type ConnectionStringParser =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.ConnectionStringParser = function();

Type.createClass(
	'GSF.Configuration.ConnectionStringParser');
```

The ConnectionStringParser type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser__ctor">ConnectionStringParser</a></td><td>
Creates a new instance of the ConnectionStringParser class.</td></tr></table>&nbsp;
<a href="#connectionstringparser-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_EndValueDelimiter">EndValueDelimiter</a></td><td>
Gets or sets the end value delimiter used to denote the end of a value in the cases where the value contains one of the delimiters defined for the connection string.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_ExplicitlySpecifyDefaults">ExplicitlySpecifyDefaults</a></td><td>
Gets or sets the flag that determines whether to explicitly specify parameter values that match their defaults when serializing settings to a connection string.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_KeyValueDelimiter">KeyValueDelimiter</a></td><td>
Gets or sets the key-value delimiter used to separate keys from values in the connection string.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_ParameterDelimiter">ParameterDelimiter</a></td><td>
Gets or sets the parameter delimiter used to separate key-value pairs in the connection string.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_SerializeUnspecifiedProperties">SerializeUnspecifiedProperties</a></td><td>
Gets or sets the flag that determines whether to include properties which are not annotated with the <a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a> in the connection string.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_StartValueDelimiter">StartValueDelimiter</a></td><td>
Gets or sets the start value delimiter used to denote the start of a value in the cases where the value contains one of the delimiters defined for the connection string.</td></tr></table>&nbsp;
<a href="#connectionstringparser-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_ComposeConnectionString">ComposeConnectionString</a></td><td>
Serializes the given *settingsObject* into a connection string.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_ConvertToPropertyType">ConvertToPropertyType</a></td><td>
Converts the given string value to the type of the given property.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_ConvertToString">ConvertToString</a></td><td>
Converts the given object to a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_GetConnectionStringProperties">GetConnectionStringProperties</a></td><td>
Gets the set of properties which are part of the connection string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_ParseConnectionString">ParseConnectionString</a></td><td>
Deserializes the connection string parameters into the given *settingsObject*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_ToConnectionString">ToConnectionString</a></td><td>
Converts XML to a connection string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_ToXML">ToXML</a></td><td>
Converts a connection string to XML.</td></tr></table>&nbsp;
<a href="#connectionstringparser-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_DefaultEndValueDelimiter">DefaultEndValueDelimiter</a></td><td>
Default value for the <a href="P_GSF_Configuration_ConnectionStringParser_EndValueDelimiter">EndValueDelimiter</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_DefaultExplicitlySpecifyDefaults">DefaultExplicitlySpecifyDefaults</a></td><td>
Default value for the <a href="P_GSF_Configuration_ConnectionStringParser_ExplicitlySpecifyDefaults">ExplicitlySpecifyDefaults</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_DefaultKeyValueDelimiter">DefaultKeyValueDelimiter</a></td><td>
Default value for the <a href="P_GSF_Configuration_ConnectionStringParser_KeyValueDelimiter">KeyValueDelimiter</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_DefaultParameterDelimiter">DefaultParameterDelimiter</a></td><td>
Default value for the <a href="P_GSF_Configuration_ConnectionStringParser_ParameterDelimiter">ParameterDelimiter</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_DefaultSerializeUnspecifiedProperties">DefaultSerializeUnspecifiedProperties</a></td><td>
Default value for the <a href="P_GSF_Configuration_ConnectionStringParser_SerializeUnspecifiedProperties">SerializeUnspecifiedProperties</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_DefaultStartValueDelimiter">DefaultStartValueDelimiter</a></td><td>
Default value for the <a href="P_GSF_Configuration_ConnectionStringParser_StartValueDelimiter">StartValueDelimiter</a> property.</td></tr></table>&nbsp;
<a href="#connectionstringparser-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#connectionstringparser-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />