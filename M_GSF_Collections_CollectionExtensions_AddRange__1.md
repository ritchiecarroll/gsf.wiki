# CollectionExtensions.AddRange(*T*) Method 
 

Adds the specified *items* to the *collection*.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void AddRange<T>(
	this <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T> collection,
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> items
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub AddRange(Of T) ( 
	collection As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of T),
	items As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
static void AddRange(
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T>^ collection, 
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ items
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member AddRange : 
        collection : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'T> * 
        items : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> unit 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(*T*)<br />The collection to which the *items* are to be added.</dd><dt>items</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The elements to be added to the *collection*.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of elements in the *collection*.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />