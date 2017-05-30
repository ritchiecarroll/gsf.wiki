# Serialization.TryGetObject(*T*) Method (Byte[], *T*)
 

**Note: This API is now obsolete.**

Attempts binary deserialization on the byte array and returns the typed object for it.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Deserialize() method instead.")]
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetObject<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] serializedObject,
	out T deserializedObject
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Deserialize() method instead.")>
Public Shared Function TryGetObject(Of T) ( 
	serializedObject As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef deserializedObject As T
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"This method will be removed in future builds, use the Deserialize() method instead.")]
generic<typename T>
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetObject(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ serializedObject, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] T% deserializedObject
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Deserialize() method instead.")>]
static member TryGetObject : 
        serializedObject : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        deserializedObject : 'T byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>serializedObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />A <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> array representing the object (*serializedObject*) to deserialize.</dd><dt>deserializedObject</dt><dd>Type: *T*<br />A type T object, passed by reference, that is used to be hold the deserialized object.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The generic type T that is to be deserialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> which indicates whether the deserialization process was successful.

## See Also


#### Reference
<a href="T_GSF_Serialization">Serialization Class</a><br /><a href="Overload_GSF_Serialization_TryGetObject">TryGetObject Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />