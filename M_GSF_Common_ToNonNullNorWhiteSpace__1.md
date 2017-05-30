# Common.ToNonNullNorWhiteSpace(*T*) Method 
 

Converts value to string; null objects, DBNull objects, empty strings or all white space strings will return specified *nonNullNorWhiteSpaceValue*.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToNonNullNorWhiteSpace<T>(
	this T value,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> nonNullNorWhiteSpaceValue = "_"
)
where T : class

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ToNonNullNorWhiteSpace(Of T As Class) ( 
	value As T,
	Optional nonNullNorWhiteSpaceValue As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "_"
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
where T : ref class
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToNonNullNorWhiteSpace(
	T value, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ nonNullNorWhiteSpaceValue = L"_"
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ToNonNullNorWhiteSpace : 
        value : 'T * 
        ?nonNullNorWhiteSpaceValue : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _nonNullNorWhiteSpaceValue = defaultArg nonNullNorWhiteSpaceValue "_"
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>  when 'T : not struct

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />Value to convert to string.</dd><dt>nonNullNorWhiteSpaceValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> to return if *value* is null.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> to convert to string.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />*value* as a string; if *value* is null, DBNull, empty or all white space, *nonNullNorWhiteSpaceValue* will be returned.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*nonNullNorWhiteSpaceValue* must not be null, an empty string or white space.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Common">Common Class</a><br /><a href="N_GSF">GSF Namespace</a><br />