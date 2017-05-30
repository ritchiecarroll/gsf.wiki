# CollectionExtensions.All Method 
 

Returns `true` if all items in <a href="http://msdn2.microsoft.com/en-us/library/x3we7ff2" target="_blank">BitArray</a> are equal to *value*.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> All(
	this <a href="http://msdn2.microsoft.com/en-us/library/x3we7ff2" target="_blank">BitArray</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function All ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/x3we7ff2" target="_blank">BitArray</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> All(
	<a href="http://msdn2.microsoft.com/en-us/library/x3we7ff2" target="_blank">BitArray</a>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member All : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/x3we7ff2" target="_blank">BitArray</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Collections.CollectionExtensions.All = function(source, value);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/x3we7ff2" target="_blank">System.Collections.BitArray</a><br />Source <a href="http://msdn2.microsoft.com/en-us/library/x3we7ff2" target="_blank">BitArray</a>.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br /><a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> value to test for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if all items in <a href="http://msdn2.microsoft.com/en-us/library/x3we7ff2" target="_blank">BitArray</a> are equal to *value*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/x3we7ff2" target="_blank">BitArray</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />