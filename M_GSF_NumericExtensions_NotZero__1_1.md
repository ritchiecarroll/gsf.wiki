# NumericExtensions.NotZero(*T*) Method (*T*, *T*)
 

Ensures parameter passed to function is not zero.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T NotZero<T>(
	this T source,
	T nonZeroReturnValue
)
where T : struct, new(), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><T>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function NotZero(Of T As {Structure, New, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of T)}) ( 
	source As T,
	nonZeroReturnValue As T
) As T
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
where T : value class, gcnew(), <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><T>
static T NotZero(
	T source, 
	T nonZeroReturnValue
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member NotZero : 
        source : 'T * 
        nonZeroReturnValue : 'T -> 'T  when 'T : struct, new() and <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><'T>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: *T*<br />Value to test for zero.</dd><dt>nonZeroReturnValue</dt><dd>Type: *T*<br />Value to return if *source* is zero.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Return type used for immediate expression</dd></dl>

#### Return Value
Type: *T*<br />A non-zero value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
To optimize performance, this function does not validate that the notZeroReturnValue is not zero.

## See Also


#### Reference
<a href="T_GSF_NumericExtensions">NumericExtensions Class</a><br /><a href="Overload_GSF_NumericExtensions_NotZero">NotZero Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />