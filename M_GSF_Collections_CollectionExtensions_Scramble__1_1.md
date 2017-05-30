# CollectionExtensions.Scramble(*TSource*) Method (IList(*TSource*), Int32)
 

Rearranges all the elements in the list into a repeatable pseudo-random order.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Scramble<TSource>(
	this <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><TSource> source,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> seed
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub Scramble(Of TSource) ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of TSource),
	seed As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TSource>
static void Scramble(
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><TSource>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> seed
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Scramble : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'TSource> * 
        seed : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(*TSource*)<br />The input list of generic types to scramble.</dd><dt>seed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A number used to calculate a starting value for the pseudo-random number sequence.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The generic type of the list.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
This function uses the <a href="http://msdn2.microsoft.com/en-us/library/ts6se2ek" target="_blank">Random</a> generator to perform the scramble using a sequence that is repeatable.

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_GSF_Collections_CollectionExtensions_Scramble">Scramble Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />