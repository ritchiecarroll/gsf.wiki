# TypeExtensions.LoadImplementations Method (Type, String, Boolean, Boolean)
 

Loads public types from assemblies in the specified *binariesDirectory* that implement the specified *type* either through class inheritance or interface implementation.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>> LoadImplementations(
	this <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> type,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> binariesDirectory,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> excludeAbstractTypes,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateReferences = true
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function LoadImplementations ( 
	type As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	binariesDirectory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	excludeAbstractTypes As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	Optional validateReferences As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^>^ LoadImplementations(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ type, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ binariesDirectory, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> excludeAbstractTypes, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateReferences = true
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member LoadImplementations : 
        type : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        binariesDirectory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        excludeAbstractTypes : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?validateReferences : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _validateReferences = defaultArg validateReferences true
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>> 

```

**JavaScript**<br />
``` JavaScript
GSF.TypeExtensions.LoadImplementations = function(type, binariesDirectory, excludeAbstractTypes, validateReferences);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> that must be implemented by the public types.</dd><dt>binariesDirectory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The directory containing the assemblies to be processed.</dd><dt>excludeAbstractTypes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true to exclude public types that are abstract; otherwise false.</dd><dt>validateReferences (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True to validate references of loaded assemblies before attempting to instantiate types; false otherwise.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>)<br />Public types that implement the specified *type*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_TypeExtensions">TypeExtensions Class</a><br /><a href="Overload_GSF_TypeExtensions_LoadImplementations">LoadImplementations Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />