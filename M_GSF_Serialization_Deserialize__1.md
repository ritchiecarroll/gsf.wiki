# Serialization.Deserialize(*T*) Method (Byte[], SerializationFormat)
 

Deserializes a serialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T Deserialize<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] serializedObject,
	<a href="T_GSF_SerializationFormat">SerializationFormat</a> serializationFormat
)

```

**VB**<br />
``` VB
Public Shared Function Deserialize(Of T) ( 
	serializedObject As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	serializationFormat As <a href="T_GSF_SerializationFormat">SerializationFormat</a>
) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
static T Deserialize(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ serializedObject, 
	<a href="T_GSF_SerializationFormat">SerializationFormat</a> serializationFormat
)
```

**F#**<br />
``` F#
static member Deserialize : 
        serializedObject : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        serializationFormat : <a href="T_GSF_SerializationFormat">SerializationFormat</a> -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>serializedObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br /><a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>s containing the serialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> that is to be deserialized.</dd><dt>serializationFormat</dt><dd>Type: <a href="T_GSF_SerializationFormat">GSF.SerializationFormat</a><br /><a href="T_GSF_SerializationFormat">SerializationFormat</a> in which the *serializedObject* was serialized.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the deserialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> to be returned.</dd></dl>

#### Return Value
Type: *T*<br />The deserialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*serializedObject* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Specified *serializationFormat* is not supported.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Serialization">Serialization Class</a><br /><a href="Overload_GSF_Serialization_Deserialize">Deserialize Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />