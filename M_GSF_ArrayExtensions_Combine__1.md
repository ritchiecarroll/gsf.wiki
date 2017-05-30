# ArrayExtensions.Combine(*T*) Method (*T*[], Int32, Int32, *T*[], Int32, Int32)
 

Combines specified portions of arrays together into a single array.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T[] Combine<T>(
	this T[] source,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sourceOffset,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sourceCount,
	T[] other,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> otherOffset,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> otherCount
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Combine(Of T) ( 
	source As T(),
	sourceOffset As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	sourceCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	other As T(),
	otherOffset As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	otherCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As T()
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
static array<T>^ Combine(
	array<T>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sourceOffset, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sourceCount, 
	array<T>^ other, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> otherOffset, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> otherCount
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Combine : 
        source : 'T[] * 
        sourceOffset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        sourceCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        other : 'T[] * 
        otherOffset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        otherCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> 'T[] 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: *T*[]<br />Source array.</dd><dt>sourceOffset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Offset into *source* array to begin copy.</dd><dt>sourceCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of bytes to copy from *source* array.</dd><dt>other</dt><dd>Type: *T*[]<br />Other array to combine to *source* array.</dd><dt>otherOffset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Offset into *other* array to begin copy.</dd><dt>otherCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of bytes to copy from *other* array.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:GSF.ArrayExtensions.Combine``1(``0[],System.Int32,System.Int32,``0[],System.Int32,System.Int32)"\]</dd></dl>

#### Return Value
Type: *T*[]<br />Combined specified portions of both arrays.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*sourceOffset* or *otherOffset* is outside the range of valid indexes for the associated array -or- *sourceCount* or *otherCount* is less than 0 -or- *sourceOffset* or *otherOffset*, and *sourceCount* or *otherCount* do not specify a valid section in the associated array.</td></tr></table>

## Remarks

Only use this function if you need a copy of the combined arrays, it will be optimal to use the Linq function <a href="http://msdn2.microsoft.com/en-us/library/bb302894" target="_blank">Concat(TSource)(IEnumerable(TSource), IEnumerable(TSource))</a> if you simply need to iterate over the combined arrays.

This function can easily throw an out of memory exception if there is not enough contiguous memory to create an array sized with the combined lengths.


## See Also


#### Reference
<a href="T_GSF_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_GSF_ArrayExtensions_Combine">Combine Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />