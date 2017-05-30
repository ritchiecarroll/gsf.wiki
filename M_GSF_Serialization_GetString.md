# Serialization.GetString Method 
 

**Note: This API is now obsolete.**

Performs XML serialization on the serializable object and returns the output as string.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Serialize() method instead.")]
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetString(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> serializableObject
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Serialize() method instead.")>
Public Shared Function GetString ( 
	serializableObject As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"This method will be removed in future builds, use the Serialize() method instead.")]
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetString(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ serializableObject
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds, use the Serialize() method instead.")>]
static member GetString : 
        serializableObject : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Serialization.GetString = function(serializableObject);
```


#### Parameters
&nbsp;<dl><dt>serializableObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The serializable object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />An XML representation of the object if the specified object can be serialized; otherwise an empty string.

## See Also


#### Reference
<a href="T_GSF_Serialization">Serialization Class</a><br /><a href="N_GSF">GSF Namespace</a><br />