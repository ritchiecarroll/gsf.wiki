# CollectionExtensions.Min(*TSource*) Method (IEnumerable(*TSource*), Func(*TSource*, *TSource*, Int32))
 

Returns the smallest item from the enumeration.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static TSource Min<TSource>(
	this <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><TSource> source,
	<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><TSource, TSource, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> comparer
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Min(Of TSource) ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of TSource),
	comparer As <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(Of TSource, TSource, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
) As TSource
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TSource>
static TSource Min(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><TSource>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><TSource, TSource, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ comparer
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Min : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'TSource> * 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><'TSource, 'TSource, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> -> 'TSource 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />An enumeration that is compared against.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(*TSource*, *TSource*, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />A delegate that takes two generic types to compare, and returns an integer based on the comparison.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The generic type used.</dd></dl>

#### Return Value
Type: *TSource*<br />Returns a generic type.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_GSF_Collections_CollectionExtensions_Min">Min Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />