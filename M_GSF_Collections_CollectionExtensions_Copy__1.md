# CollectionExtensions.Copy(*T*) Method 
 

Returns a copy of the <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T[] Copy<T>(
	this T[] source,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Copy(Of T) ( 
	source As T(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As T()
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
static array<T>^ Copy(
	array<T>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Copy : 
        source : 'T[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> 'T[] 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: *T*[]<br />The source <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> whose elements are to be copied.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The source array index from where the elements are to be copied.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of elements to be copied starting from the startIndex.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> to be copied.</dd></dl>

#### Return Value
Type: *T*[]<br />An <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> of elements copied from the specified portion of the source <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* is outside the range of valid indexes for the source <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> -or- *length* is less than 0.</td></tr></table>

## Remarks
Returned <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> will be extended as needed to make it the specified *length*, but it will never be less than the source <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> length - *startIndex*.

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />