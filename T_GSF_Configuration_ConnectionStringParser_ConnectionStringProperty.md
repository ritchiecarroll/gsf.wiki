# ConnectionStringParser.ConnectionStringProperty Class
 

Stores reflected information from a <a href="F_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty_PropertyInfo">PropertyInfo</a> object used to parse connection strings.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Configuration.ConnectionStringParser.ConnectionStringProperty<br />
**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected class ConnectionStringProperty
```

**VB**<br />
``` VB
Protected Class ConnectionStringProperty
```

**C++**<br />
``` C++
protected ref class ConnectionStringProperty
```

**F#**<br />
``` F#
type ConnectionStringProperty =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.ConnectionStringProperty = function();

Type.createClass(
	'GSF.Configuration.ConnectionStringProperty');
```

The ConnectionStringParser.ConnectionStringProperty type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty__ctor">ConnectionStringParser.ConnectionStringProperty</a></td><td>
Creates a new instance of the ConnectionStringParser.ConnectionStringProperty class.</td></tr></table>&nbsp;
<a href="#connectionstringparser.connectionstringproperty-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#connectionstringparser.connectionstringproperty-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty_Converter">Converter</a></td><td>
The type converter used to convert the value of this property to and from a string.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty_DefaultValue">DefaultValue</a></td><td>
The default value of the property if its value is not explicitly specified in the connection string.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty_Names">Names</a></td><td>
The name of the property as it appears in the connection string.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty_PropertyInfo">PropertyInfo</a></td><td>
The <a href="F_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty_PropertyInfo">PropertyInfo</a> object.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty_Required">Required</a></td><td>
Indicates whether or not the property is required to be explicitly defined in the connection string.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty_ValidationAttributes">ValidationAttributes</a></td><td>
Gets all validation attributes that may be applied to the property.</td></tr></table>&nbsp;
<a href="#connectionstringparser.connectionstringproperty-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#connectionstringparser.connectionstringproperty-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />