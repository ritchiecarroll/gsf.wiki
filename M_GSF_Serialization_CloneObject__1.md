# Serialization.CloneObject(*T*) Method 
 

**Note: This API is now obsolete.**

Creates a clone of a serializable object.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds.")]
public static T CloneObject<T>(
	T sourceObject
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds.")>
Public Shared Function CloneObject(Of T) ( 
	sourceObject As T
) As T
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"This method will be removed in future builds.")]
generic<typename T>
static T CloneObject(
	T sourceObject
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("This method will be removed in future builds.")>]
static member CloneObject : 
        sourceObject : 'T -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>sourceObject</dt><dd>Type: *T*<br />The type source to be cloned.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the cloned object.</dd></dl>

#### Return Value
Type: *T*<br />A clone of *sourceObject*.

## See Also


#### Reference
<a href="T_GSF_Serialization">Serialization Class</a><br /><a href="N_GSF">GSF Namespace</a><br />