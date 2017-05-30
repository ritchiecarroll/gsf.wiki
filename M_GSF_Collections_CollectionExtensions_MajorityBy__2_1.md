# CollectionExtensions.MajorityBy(*TSource*, *TKey*) Method (IEnumerable(*TSource*), *TSource*, Func(*TSource*, *TKey*), Boolean, IEqualityComparer(*TKey*))
 

Returns the majority value in the collection, or *defaultValue* if no item represents the majority.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static TSource MajorityBy<TSource, TKey>(
	this <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><TSource> source,
	TSource defaultValue,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TSource, TKey> keySelector,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> forwardSearch = true,
	<a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><TKey> comparer = null
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function MajorityBy(Of TSource, TKey) ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of TSource),
	defaultValue As TSource,
	keySelector As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of TSource, TKey),
	Optional forwardSearch As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional comparer As <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a>(Of TKey) = Nothing
) As TSource
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TSource, typename TKey>
static TSource MajorityBy(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><TSource>^ source, 
	TSource defaultValue, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TSource, TKey>^ keySelector, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> forwardSearch = true, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><TKey>^ comparer = nullptr
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member MajorityBy : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'TSource> * 
        defaultValue : 'TSource * 
        keySelector : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'TSource, 'TKey> * 
        ?forwardSearch : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?comparer : <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><'TKey> 
(* Defaults:
        let _forwardSearch = defaultArg forwardSearch true
        let _comparer = defaultArg comparer null
*)
-> 'TSource 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />An enumeration over which to find the majority element.</dd><dt>defaultValue</dt><dd>Type: *TSource*<br />Default value to return if no item represents the majority.</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *TKey*)<br />A delegate that takes an object and produces the key for comparison.</dd><dt>forwardSearch (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` to search forward in *source*; otherwise `false` to search backwards.</dd><dt>comparer (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />The <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> implementation to use when comparing keys, or `null` to use the default comparer for the type of the key.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of elements in the *source*.</dd><dt>TKey</dt><dd>The generic type of the objects to be compared.</dd></dl>

#### Return Value
Type: *TSource*<br />The majority value in the collection.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_GSF_Collections_CollectionExtensions_MajorityBy">MajorityBy Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />