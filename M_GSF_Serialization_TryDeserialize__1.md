# Serialization.TryDeserialize(*T*) Method (Byte[], SerializationFormat, *T*)
 

Attempts to deserialize a serialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryDeserialize<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] serializedObject,
	<a href="T_GSF_SerializationFormat">SerializationFormat</a> serializationFormat,
	out T deserializedObject
)

```

**VB**<br />
``` VB
Public Shared Function TryDeserialize(Of T) ( 
	serializedObject As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	serializationFormat As <a href="T_GSF_SerializationFormat">SerializationFormat</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef deserializedObject As T
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
generic<typename T>
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryDeserialize(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ serializedObject, 
	<a href="T_GSF_SerializationFormat">SerializationFormat</a> serializationFormat, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] T% deserializedObject
)
```

**F#**<br />
``` F#
static member TryDeserialize : 
        serializedObject : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        serializationFormat : <a href="T_GSF_SerializationFormat">SerializationFormat</a> * 
        deserializedObject : 'T byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>serializedObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br /><a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>s containing the serialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> that is to be deserialized.</dd><dt>serializationFormat</dt><dd>Type: <a href="T_GSF_SerializationFormat">GSF.SerializationFormat</a><br /><a href="T_GSF_SerializationFormat">SerializationFormat</a> in which the *serializedObject* was serialized.</dd><dt>deserializedObject</dt><dd>Type: *T*<br />Deserialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the deserialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> to be returned.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`if deserialization succeeded; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_Serialization">Serialization Class</a><br /><a href="Overload_GSF_Serialization_TryDeserialize">TryDeserialize Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />