# Serialization.Serialize(*T*) Method (*T*, SerializationFormat, Stream)
 

Serializes an <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Serialize<T>(
	T serializableObject,
	<a href="T_GSF_SerializationFormat">SerializationFormat</a> serializationFormat,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> serializedOutput
)

```

**VB**<br />
``` VB
Public Shared Sub Serialize(Of T) ( 
	serializableObject As T,
	serializationFormat As <a href="T_GSF_SerializationFormat">SerializationFormat</a>,
	serializedOutput As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
)
```

**C++**<br />
``` C++
public:
generic<typename T>
static void Serialize(
	T serializableObject, 
	<a href="T_GSF_SerializationFormat">SerializationFormat</a> serializationFormat, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ serializedOutput
)
```

**F#**<br />
``` F#
static member Serialize : 
        serializableObject : 'T * 
        serializationFormat : <a href="T_GSF_SerializationFormat">SerializationFormat</a> * 
        serializedOutput : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> unit 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>serializableObject</dt><dd>Type: *T*<br /><a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> to be serialized.</dd><dt>serializationFormat</dt><dd>Type: <a href="T_GSF_SerializationFormat">GSF.SerializationFormat</a><br /><a href="T_GSF_SerializationFormat">SerializationFormat</a> in which the *serializableObject* is to be serialized.</dd><dt>serializedOutput</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> where the *serializableObject* is to be serialized.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the *serializableObject*.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*serializedOutput* or *serializableObject* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Specified *serializationFormat* is not supported.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Serialization">Serialization Class</a><br /><a href="Overload_GSF_Serialization_Serialize">Serialize Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />