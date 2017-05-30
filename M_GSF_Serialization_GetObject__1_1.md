# Serialization.GetObject(*T*) Method (String)
 

**Note: This API is now obsolete.**

Performs XML deserialization on the XML string and returns the typed object for it.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Deserialize() method instead.")]
public static T GetObject<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> serializedObject
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Deserialize() method instead.")>
Public Shared Function GetObject(Of T) ( 
	serializedObject As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As T
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"This method will be removed in future builds, use the Deserialize() method instead.")]
generic<typename T>
static T GetObject(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ serializedObject
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Deserialize() method instead.")>]
static member GetObject : 
        serializedObject : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>serializedObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representing the object (*serializedObject*) to deserialize.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to create from the serialized string *serializedObject*.</dd></dl>

#### Return Value
Type: *T*<br />A type T based on *serializedObject*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>An error occurred during deserialization. The original exception is available using the InnerException property.</td></tr></table>

## Remarks
This function will throw an error during deserialization if the input data is invalid, consider using TryGetObject to prevent needing to implement exception handling.

## See Also


#### Reference
<a href="T_GSF_Serialization">Serialization Class</a><br /><a href="Overload_GSF_Serialization_GetObject">GetObject Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />