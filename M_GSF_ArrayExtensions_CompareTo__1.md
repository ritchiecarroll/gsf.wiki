# ArrayExtensions.CompareTo(*T*) Method (*T*[], Int32, *T*[], Int32, Int32)
 

Returns comparison results of two binary arrays.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo<T>(
	this T[] source,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sourceOffset,
	T[] other,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> otherOffset,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
where T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><T>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function CompareTo(Of T As {<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of T)}) ( 
	source As T(),
	sourceOffset As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	other As T(),
	otherOffset As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
where T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><T>
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	array<T>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sourceOffset, 
	array<T>^ other, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> otherOffset, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member CompareTo : 
        source : 'T[] * 
        sourceOffset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        other : 'T[] * 
        otherOffset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>  when 'T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> and <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><'T>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: *T*[]<br />Source array.</dd><dt>sourceOffset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Offset into *source* array to begin compare.</dd><dt>other</dt><dd>Type: *T*[]<br />Other array to compare to *source* array.</dd><dt>otherOffset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Offset into *other* array to begin compare.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of bytes to compare in both arrays.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:GSF.ArrayExtensions.CompareTo``1(``0[],System.Int32,``0[],System.Int32,System.Int32)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />
A signed integer that indicates the relative comparison of *source* array and *other* array.
&nbsp;<table><tr><th>Return Value</th><th>Description</th></tr><tr><td>Less than zero</td><td>Source array is less than other array.</td></tr><tr><td>Zero</td><td>Source array is equal to other array.</td></tr><tr><td>Greater than zero</td><td>Source array is greater than other array.</td></tr></table>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*sourceOffset* or *otherOffset* is outside the range of valid indexes for the associated array -or- *count* is less than 0 -or- *sourceOffset* or *otherOffset* and *count* do not specify a valid section in the associated array.</td></tr></table>

## Remarks
Note that if both arrays are `null` the arrays will be considered equal. If one array is `null` and the other array is not `null`, the non-null array will be considered larger.

## See Also


#### Reference
<a href="T_GSF_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_GSF_ArrayExtensions_CompareTo">CompareTo Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />