# Serialization Class
 

Common serialization related functions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Serialization<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Serialization
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class Serialization
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class Serialization abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type Serialization =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Serialization = function();

Type.createClass(
	'GSF.Serialization');
```

The Serialization type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_CloneObject__1">CloneObject(T)</a></td><td> **Obsolete. **
Creates a clone of a serializable object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_Deserialize__1">Deserialize(T)(Byte[], SerializationFormat)</a></td><td>
Deserializes a serialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_Deserialize__1_1">Deserialize(T)(Stream, SerializationFormat)</a></td><td>
Deserializes a serialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_GetBytes">GetBytes</a></td><td> **Obsolete. **
Performs binary serialization on the serializable object and returns the output as byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_GetObject">GetObject(Byte[])</a></td><td> **Obsolete. **
Performs binary deserialization on the byte array and returns the object for it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_GetObject__1">GetObject(T)(Byte[])</a></td><td> **Obsolete. **
Performs binary deserialization on the byte array and returns the typed object for it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_GetObject__1_1">GetObject(T)(String)</a></td><td> **Obsolete. **
Performs XML deserialization on the XML string and returns the typed object for it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_GetOrDefault__1">GetOrDefault(T)</a></td><td>
Gets <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> value for specified *name*; otherwise *defaultValue*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_GetStream">GetStream</a></td><td> **Obsolete. **
Performs binary serialization on the serializable object and returns the serialized object as a stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_GetString">GetString</a></td><td> **Obsolete. **
Performs XML serialization on the serializable object and returns the output as string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_Serialize__1">Serialize(T)(T, SerializationFormat)</a></td><td>
Serializes an <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_Serialize__1_1">Serialize(T)(T, SerializationFormat, Stream)</a></td><td>
Serializes an <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_TryDeserialize__1">TryDeserialize(T)(Byte[], SerializationFormat, T)</a></td><td>
Attempts to deserialize a serialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_TryDeserialize__1_1">TryDeserialize(T)(Stream, SerializationFormat, T)</a></td><td>
Attempts to deserialize a serialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_TryGetObject">TryGetObject(Byte[], Object)</a></td><td> **Obsolete. **
Attempts binary deserialization on the byte array and returns the typed object for it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_TryGetObject__1">TryGetObject(T)(Byte[], T)</a></td><td> **Obsolete. **
Attempts binary deserialization on the byte array and returns the typed object for it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Serialization_TryGetObject__1_1">TryGetObject(T)(String, T)</a></td><td> **Obsolete. **
Attempts XML deserialization on the XML string and returns the typed object for it.</td></tr></table>&nbsp;
<a href="#serialization-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Serialization_LegacyBinder">LegacyBinder</a></td><td>
Serialization binder used to deserialize files that were serialized using the old library frameworks (TVA Code Library, Time Series Framework, TVA.PhasorProtocols, and PMU Connection Tester) into classes in the Grid Solutions Framework.</td></tr></table>&nbsp;
<a href="#serialization-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />