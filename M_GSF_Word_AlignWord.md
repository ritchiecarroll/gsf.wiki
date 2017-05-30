# Word.AlignWord Method (Int16)
 

Aligns word value on a 16-bit boundary.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> AlignWord(
	this <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> word
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function AlignWord ( 
	word As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> AlignWord(
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> word
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member AlignWord : 
        word : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Word.AlignWord = function(word);
```


#### Parameters
&nbsp;<dl><dt>word</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />Word value to align.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a><br />Word value aligned to next 16-bit boundary.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Word">Word Class</a><br /><a href="Overload_GSF_Word_AlignWord">AlignWord Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />