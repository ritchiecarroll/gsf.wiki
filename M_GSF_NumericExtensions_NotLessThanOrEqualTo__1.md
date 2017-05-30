# NumericExtensions.NotLessThanOrEqualTo(*T*) Method 
 

Ensures test parameter passed to function is not less than or equal to the specified value.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T NotLessThanOrEqualTo<T>(
	this T source,
	T notLessThanOrEqualToValue,
	T alternateValue
)
where T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><T>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function NotLessThanOrEqualTo(Of T As {<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of T)}) ( 
	source As T,
	notLessThanOrEqualToValue As T,
	alternateValue As T
) As T
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
where T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><T>
static T NotLessThanOrEqualTo(
	T source, 
	T notLessThanOrEqualToValue, 
	T alternateValue
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member NotLessThanOrEqualTo : 
        source : 'T * 
        notLessThanOrEqualToValue : 'T * 
        alternateValue : 'T -> 'T  when 'T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> and <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><'T>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: *T*<br />Value to test.</dd><dt>notLessThanOrEqualToValue</dt><dd>Type: *T*<br />Value that represents the lower limit for the source.</dd><dt>alternateValue</dt><dd>Type: *T*<br />Value to return if *source* is less than or equal to *notLessThanOrEqualToValue*.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Structure or class that implements IComparable(Of T) (e.g., Double, Single, Integer, etc.).</dd></dl>

#### Return Value
Type: *T*<br />A value not less than or equal to notLessThanOrEqualToValue.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
To optimize performance, this function does not validate that the notLessThanOrEqualToValue is not less than or equal to the alternateValue.

## See Also


#### Reference
<a href="T_GSF_NumericExtensions">NumericExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />