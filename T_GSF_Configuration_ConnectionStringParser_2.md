# ConnectionStringParser(*TParameterAttribute*, *TNestedSettingsAttribute*) Class
 

Parses connection strings based on a settings object whose properties are annotated with *TParameterAttribute* and *TNestedSettingsAttribute*.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Configuration_ConnectionStringParser">GSF.Configuration.ConnectionStringParser</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Configuration_ConnectionStringParser_1">GSF.Configuration.ConnectionStringParser</a>(*TParameterAttribute*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Configuration.ConnectionStringParser(TParameterAttribute, TNestedSettingsAttribute)<br />
**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ConnectionStringParser<TParameterAttribute, TNestedSettingsAttribute> : <a href="T_GSF_Configuration_ConnectionStringParser_1">ConnectionStringParser</a><TParameterAttribute>
where TParameterAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
where TNestedSettingsAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>

```

**VB**<br />
``` VB
Public Class ConnectionStringParser(Of TParameterAttribute As <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>, TNestedSettingsAttribute As <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>)
	Inherits <a href="T_GSF_Configuration_ConnectionStringParser_1">ConnectionStringParser</a>(Of TParameterAttribute)
```

**C++**<br />
``` C++
generic<typename TParameterAttribute, typename TNestedSettingsAttribute>
where TParameterAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
where TNestedSettingsAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
public ref class ConnectionStringParser : public <a href="T_GSF_Configuration_ConnectionStringParser_1">ConnectionStringParser</a><TParameterAttribute>
```

**F#**<br />
``` F#
type ConnectionStringParser<'TParameterAttribute, 'TNestedSettingsAttribute when 'TParameterAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> when 'TNestedSettingsAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>> =  
    class
        inherit <a href="T_GSF_Configuration_ConnectionStringParser_1">ConnectionStringParser</a><'TParameterAttribute>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TParameterAttribute</dt><dd>The type of the attribute to search for when determining whether to serialize a property to the connection string.</dd><dt>TNestedSettingsAttribute</dt><dd>The type of the attribute to search for when determining which parameters are to be parsed recursively as connection strings.</dd></dl>&nbsp;
The ConnectionStringParser(TParameterAttribute, TNestedSettingsAttribute) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_2__ctor">ConnectionStringParser(TParameterAttribute, TNestedSettingsAttribute)</a></td><td>
Initializes a new instance of the ConnectionStringParser(TParameterAttribute, TNestedSettingsAttribute) class</td></tr></table>&nbsp;
<a href="#connectionstringparser(*tparameterattribute*,-*tnestedsettingsattribute*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_EndValueDelimiter">EndValueDelimiter</a></td><td>
Gets or sets the end value delimiter used to denote the end of a value in the cases where the value contains one of the delimiters defined for the connection string.
 (Inherited from <a href="T_GSF_Configuration_ConnectionStringParser">ConnectionStringParser</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_ExplicitlySpecifyDefaults">ExplicitlySpecifyDefaults</a></td><td>
Gets or sets the flag that determines whether to explicitly specify parameter values that match their defaults when serializing settings to a connection string.
 (Inherited from <a href="T_GSF_Configuration_ConnectionStringParser">ConnectionStringParser</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_KeyValueDelimiter">KeyValueDelimiter</a></td><td>
Gets or sets the key-value delimiter used to separate keys from values in the connection string.
 (Inherited from <a href="T_GSF_Configuration_ConnectionStringParser">ConnectionStringParser</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_ParameterDelimiter">ParameterDelimiter</a></td><td>
Gets or sets the parameter delimiter used to separate key-value pairs in the connection string.
 (Inherited from <a href="T_GSF_Configuration_ConnectionStringParser">ConnectionStringParser</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_1_SerializeUnspecifiedProperties">SerializeUnspecifiedProperties</a></td><td>
Redefined to throw an exception. This property has no meaning when property serialization is determined by the existence of the typed parameter.
 (Inherited from <a href="T_GSF_Configuration_ConnectionStringParser_1">ConnectionStringParser(TParameterAttribute)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConnectionStringParser_StartValueDelimiter">StartValueDelimiter</a></td><td>
Gets or sets the start value delimiter used to denote the start of a value in the cases where the value contains one of the delimiters defined for the connection string.
 (Inherited from <a href="T_GSF_Configuration_ConnectionStringParser">ConnectionStringParser</a>.)</td></tr></table>&nbsp;
<a href="#connectionstringparser(*tparameterattribute*,-*tnestedsettingsattribute*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_2_ComposeConnectionString">ComposeConnectionString</a></td><td>
Serializes the given *settingsObject* into a connection string.
 (Overrides <a href="M_GSF_Configuration_ConnectionStringParser_ComposeConnectionString">ConnectionStringParser.ComposeConnectionString(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_ConvertToPropertyType">ConvertToPropertyType</a></td><td>
Converts the given string value to the type of the given property.
 (Inherited from <a href="T_GSF_Configuration_ConnectionStringParser">ConnectionStringParser</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_ConvertToString">ConvertToString</a></td><td>
Converts the given object to a string.
 (Inherited from <a href="T_GSF_Configuration_ConnectionStringParser">ConnectionStringParser</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_1_GetConnectionStringProperties">GetConnectionStringProperties</a></td><td>
Gets the set of properties which are part of the connection string.
 (Inherited from <a href="T_GSF_Configuration_ConnectionStringParser_1">ConnectionStringParser(TParameterAttribute)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_2_ParseConnectionString">ParseConnectionString</a></td><td>
Deserializes the connection string parameters into the given *settingsObject*.
 (Overrides <a href="M_GSF_Configuration_ConnectionStringParser_ParseConnectionString">ConnectionStringParser.ParseConnectionString(String, Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#connectionstringparser(*tparameterattribute*,-*tnestedsettingsattribute*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#connectionstringparser(*tparameterattribute*,-*tnestedsettingsattribute*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />