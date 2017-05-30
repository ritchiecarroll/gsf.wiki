# AssemblyExtensions.Debuggable Method 
 

Gets a boolean value indicating if the <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a> was built in debug mode.

**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Debuggable(
	this <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a> assemblyInstance
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Debuggable ( 
	assemblyInstance As <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Debuggable(
	<a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a>^ assemblyInstance
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Debuggable : 
        assemblyInstance : <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Reflection.AssemblyExtensions.Debuggable = function(assemblyInstance);
```


#### Parameters
&nbsp;<dl><dt>assemblyInstance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a><br />Source assembly.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the assembly was built in debug mode; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Reflection_AssemblyExtensions">AssemblyExtensions Class</a><br /><a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />