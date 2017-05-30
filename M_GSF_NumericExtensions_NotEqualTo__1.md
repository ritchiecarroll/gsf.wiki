# NumericExtensions.NotEqualTo(*T*) Method 
 

Ensures test parameter passed to function is not equal to the specified value.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T NotEqualTo<T>(
	this T source,
	T notEqualToValue,
	T alternateValue
)
where T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><T>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function NotEqualTo(Of T As {<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of T)}) ( 
	source As T,
	notEqualToValue As T,
	alternateValue As T
) As T
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
where T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><T>
static T NotEqualTo(
	T source, 
	T notEqualToValue, 
	T alternateValue
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member NotEqualTo : 
        source : 'T * 
        notEqualToValue : 'T * 
        alternateValue : 'T -> 'T  when 'T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> and <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><'T>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: *T*<br />Value to test.</dd><dt>notEqualToValue</dt><dd>Type: *T*<br />Value that represents the undesired value (e.g., zero).</dd><dt>alternateValue</dt><dd>Type: *T*<br />Value to return if *source* is equal to the undesired value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Structure or class that implements IEquatable(Of T) (e.g., Double, Single, Integer, etc.).</dd></dl>

#### Return Value
Type: *T*<br />A value not equal to notEqualToValue.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
To optimize performance, this function does not validate that the notEqualToValue is not equal to the alternateValue.

## See Also


#### Reference
<a href="T_GSF_NumericExtensions">NumericExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />