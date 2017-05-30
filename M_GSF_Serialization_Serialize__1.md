# Serialization.Serialize(*T*) Method (*T*, SerializationFormat)
 

Serializes an <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] Serialize<T>(
	T serializableObject,
	<a href="T_GSF_SerializationFormat">SerializationFormat</a> serializationFormat
)

```

**VB**<br />
``` VB
Public Shared Function Serialize(Of T) ( 
	serializableObject As T,
	serializationFormat As <a href="T_GSF_SerializationFormat">SerializationFormat</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
generic<typename T>
static array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ Serialize(
	T serializableObject, 
	<a href="T_GSF_SerializationFormat">SerializationFormat</a> serializationFormat
)
```

**F#**<br />
``` F#
static member Serialize : 
        serializableObject : 'T * 
        serializationFormat : <a href="T_GSF_SerializationFormat">SerializationFormat</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>serializableObject</dt><dd>Type: *T*<br /><a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> to be serialized.</dd><dt>serializationFormat</dt><dd>Type: <a href="T_GSF_SerializationFormat">GSF.SerializationFormat</a><br /><a href="T_GSF_SerializationFormat">SerializationFormat</a> in which the *serializableObject* is to be serialized.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the *serializableObject*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />An <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> of the serialized <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*serializableObject* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Specified *serializationFormat* is not supported.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Serialization">Serialization Class</a><br /><a href="Overload_GSF_Serialization_Serialize">Serialize Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />