# CollectionExtensions.MinBy(*TSource*, *TKey*) Method 
 

Selects the smallest item from the enumeration.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static TSource MinBy<TSource, TKey>(
	this <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><TSource> source,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TSource, TKey> keySelector
)
where TKey : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function MinBy(Of TSource, TKey As <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>) ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of TSource),
	keySelector As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of TSource, TKey)
) As TSource
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TSource, typename TKey>
where TKey : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
static TSource MinBy(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><TSource>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TSource, TKey>^ keySelector
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member MinBy : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'TSource> * 
        keySelector : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'TSource, 'TKey> -> 'TSource  when 'TKey : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />An enumeration that contains the objects to be selected from.</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *TKey*)<br />A delegate that takes an object and produces the key for comparison.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The generic type of the objects to be selected from.</dd><dt>TKey</dt><dd>The generic type of the objects to be compared.</dd></dl>

#### Return Value
Type: *TSource*<br />Returns the smallest item from the enumeration.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />