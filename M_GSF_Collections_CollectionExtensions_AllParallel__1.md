# CollectionExtensions.AllParallel(*TSource*) Method 
 

Determines whether all elements of a sequence satisfy a condition with each item being tested in parallel.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AllParallel<TSource>(
	this <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><TSource> source,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TSource, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> predicate,
	<a href="http://msdn2.microsoft.com/en-us/library/dd992372" target="_blank">ParallelOptions</a> options = null
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function AllParallel(Of TSource) ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of TSource),
	predicate As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of TSource, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>),
	Optional options As <a href="http://msdn2.microsoft.com/en-us/library/dd992372" target="_blank">ParallelOptions</a> = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TSource>
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AllParallel(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><TSource>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TSource, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>>^ predicate, 
	<a href="http://msdn2.microsoft.com/en-us/library/dd992372" target="_blank">ParallelOptions</a>^ options = nullptr
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member AllParallel : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'TSource> * 
        predicate : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'TSource, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> * 
        ?options : <a href="http://msdn2.microsoft.com/en-us/library/dd992372" target="_blank">ParallelOptions</a> 
(* Defaults:
        let _options = defaultArg options null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> that contains the elements to apply the predicate to.</dd><dt>predicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />A function to test each element for a condition.</dd><dt>options (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd992372" target="_blank">System.Threading.Tasks.ParallelOptions</a><br />Any <a href="http://msdn2.microsoft.com/en-us/library/dd992372" target="_blank">ParallelOptions</a> to apply.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The type of the elements of *source*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if every element of the source sequence passes the test in the specified predicate, or if the sequence is empty; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*source* or *predicate* is `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />