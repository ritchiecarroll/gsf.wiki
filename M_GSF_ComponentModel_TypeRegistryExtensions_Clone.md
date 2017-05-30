# TypeRegistryExtensions.Clone Method 
 

Clones the specified *typeRegistry*.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static TypeRegistry Clone(
	this TypeRegistry typeRegistry
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Clone ( 
	typeRegistry As TypeRegistry
) As TypeRegistry
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static TypeRegistry^ Clone(
	TypeRegistry^ typeRegistry
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Clone : 
        typeRegistry : TypeRegistry -> TypeRegistry 

```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.TypeRegistryExtensions.Clone = function(typeRegistry);
```


#### Parameters
&nbsp;<dl><dt>typeRegistry</dt><dd>Type: TypeRegistry<br />TypeRegistry to clone.</dd></dl>

#### Return Value
Type: TypeRegistry<br />Clone of the specified *typeRegistry*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type TypeRegistry. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_ComponentModel_TypeRegistryExtensions">TypeRegistryExtensions Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />