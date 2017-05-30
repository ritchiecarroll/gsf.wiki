# Serialization.GetStream Method 
 

**Note: This API is now obsolete.**

Performs binary serialization on the serializable object and returns the serialized object as a stream.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Serialize() method instead.")]
public static <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a> GetStream(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> serializableObject
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Serialize() method instead.")>
Public Shared Function GetStream ( 
	serializableObject As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"This method will be removed in future builds, use the Serialize() method instead.")]
static <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a>^ GetStream(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ serializableObject
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Serialize() method instead.")>]
static member GetStream : 
        serializableObject : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Serialization.GetStream = function(serializableObject);
```


#### Parameters
&nbsp;<dl><dt>serializableObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The serializable object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a><br />A memory stream representation of the object if the specified object can be serialized; otherwise an empty stream.

## See Also


#### Reference
<a href="T_GSF_Serialization">Serialization Class</a><br /><a href="N_GSF">GSF Namespace</a><br />