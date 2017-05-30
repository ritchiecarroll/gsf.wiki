# CollectionExtensions.LoadDelimitedString(*TSource*) Method (IList(*TSource*), String, String[], Func(String, *TSource*))
 

Appends items parsed from delimited string, created with ToDelimitedString, into the given list.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void LoadDelimitedString<TSource>(
	this <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><TSource> destination,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> delimitedString,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] delimiters,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, TSource> convertFromString
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub LoadDelimitedString(Of TSource) ( 
	destination As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of TSource),
	delimitedString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	delimiters As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>(),
	convertFromString As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, TSource)
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TSource>
static void LoadDelimitedString(
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><TSource>^ destination, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ delimitedString, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ delimiters, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, TSource>^ convertFromString
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member LoadDelimitedString : 
        destination : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'TSource> * 
        delimitedString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        delimiters : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] * 
        convertFromString : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, 'TSource> -> unit 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>destination</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(*TSource*)<br />The list we are adding items to.</dd><dt>delimitedString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The delimited string to parse for items.</dd><dt>delimiters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />An array of delimiters to look for in the *delimitedString* as the delimiter.</dd><dt>convertFromString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, *TSource*)<br />Delegate that takes a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> and converts to type TSource.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The generic type used.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
Items that are converted are added to list. The list is not cleared in advance.

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_GSF_Collections_CollectionExtensions_LoadDelimitedString">LoadDelimitedString Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />