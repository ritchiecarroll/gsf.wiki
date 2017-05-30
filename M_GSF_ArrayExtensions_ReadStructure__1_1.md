# ArrayExtensions.ReadStructure(*T*) Method (BinaryReader)
 

Reads a structure from a <a href="http://msdn2.microsoft.com/en-us/library/a4b8basy" target="_blank">BinaryReader</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T ReadStructure<T>(
	this <a href="http://msdn2.microsoft.com/en-us/library/a4b8basy" target="_blank">BinaryReader</a> reader
)
where T : struct, new()

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ReadStructure(Of T As {Structure, New}) ( 
	reader As <a href="http://msdn2.microsoft.com/en-us/library/a4b8basy" target="_blank">BinaryReader</a>
) As T
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
where T : value class, gcnew()
static T ReadStructure(
	<a href="http://msdn2.microsoft.com/en-us/library/a4b8basy" target="_blank">BinaryReader</a>^ reader
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ReadStructure : 
        reader : <a href="http://msdn2.microsoft.com/en-us/library/a4b8basy" target="_blank">BinaryReader</a> -> 'T  when 'T : struct, new()

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>reader</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a4b8basy" target="_blank">System.IO.BinaryReader</a><br /><a href="http://msdn2.microsoft.com/en-us/library/a4b8basy" target="_blank">BinaryReader</a> positioned at desired structure.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of structure to read.</dd></dl>

#### Return Value
Type: *T*<br />A structure read from <a href="http://msdn2.microsoft.com/en-us/library/a4b8basy" target="_blank">BinaryReader</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/a4b8basy" target="_blank">BinaryReader</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_GSF_ArrayExtensions_ReadStructure">ReadStructure Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />