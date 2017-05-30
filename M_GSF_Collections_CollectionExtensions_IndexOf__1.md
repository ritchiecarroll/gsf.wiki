# CollectionExtensions.IndexOf(*T*) Method 
 

Returns the index of the first element of the sequence that satisfies a condition or `-1` if no such element is found.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> IndexOf<T>(
	this <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T> source,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> predicate
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function IndexOf(Of T) ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of T),
	predicate As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of T, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> IndexOf(
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>>^ predicate
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member IndexOf : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'T> * 
        predicate : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'T, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(*T*)<br />A <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a> to find an index in.</dd><dt>predicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />A function to test each element for a condition.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of *source*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Index of the first element in *source* that matches the specified *predicate*; otherwise, `-1`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />