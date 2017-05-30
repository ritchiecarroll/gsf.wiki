# ArrayExtensions.Combine(*T*) Method (*T*[], *T*[], *T*[], *T*[], *T*[])
 

Combines arrays together into a single array.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T[] Combine<T>(
	this T[] source,
	T[] other1,
	T[] other2,
	T[] other3,
	T[] other4
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Combine(Of T) ( 
	source As T(),
	other1 As T(),
	other2 As T(),
	other3 As T(),
	other4 As T()
) As T()
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
static array<T>^ Combine(
	array<T>^ source, 
	array<T>^ other1, 
	array<T>^ other2, 
	array<T>^ other3, 
	array<T>^ other4
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Combine : 
        source : 'T[] * 
        other1 : 'T[] * 
        other2 : 'T[] * 
        other3 : 'T[] * 
        other4 : 'T[] -> 'T[] 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: *T*[]<br />Source array.</dd><dt>other1</dt><dd>Type: *T*[]<br />First array to combine to *source* array.</dd><dt>other2</dt><dd>Type: *T*[]<br />Second array to combine to *source* array.</dd><dt>other3</dt><dd>Type: *T*[]<br />Third array to combine to *source* array.</dd><dt>other4</dt><dd>Type: *T*[]<br />Fourth array to combine to *source* array.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:GSF.ArrayExtensions.Combine``1(``0[],``0[],``0[],``0[],``0[])"\]</dd></dl>

#### Return Value
Type: *T*[]<br />Combined arrays.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks

Only use this function if you need a copy of the combined arrays, it will be optimal to use the Linq function <a href="http://msdn2.microsoft.com/en-us/library/bb302894" target="_blank">Concat(TSource)(IEnumerable(TSource), IEnumerable(TSource))</a> if you simply need to iterate over the combined arrays.

This function can easily throw an out of memory exception if there is not enough contiguous memory to create an array sized with the combined lengths.


## See Also


#### Reference
<a href="T_GSF_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_GSF_ArrayExtensions_Combine">Combine Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />