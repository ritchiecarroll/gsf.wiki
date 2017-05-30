# ListExtensions.RemoveWhere(*T*) Method 
 

Iterates through each item in the list. Allowing items to be removed from the list.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RemoveWhere<T>(
	this <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><T> list,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> shouldRemove
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function RemoveWhere(Of T) ( 
	list As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of T),
	shouldRemove As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of T, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RemoveWhere(
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><T>^ list, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>>^ shouldRemove
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member RemoveWhere : 
        list : <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><'T> * 
        shouldRemove : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'T, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>list</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">System.Collections.Generic.List</a>(*T*)<br />the list to iterate though</dd><dt>shouldRemove</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />the function to call to determine if the items should be removed from the list.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:GSF.Collections.ListExtensions.RemoveWhere``1(System.Collections.Generic.List{``0},System.Func{``0,System.Boolean})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of items removed from the list.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
In order to minimize the overhead of a removal. Any item removed with be replaced with the last item in the list. Therefore Sequence will not be preserved using this method.

## See Also


#### Reference
<a href="T_GSF_Collections_ListExtensions">ListExtensions Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />