# EnumExtensions.GetEnumValueOrDefault(*T*) Method (Object, Object)
 

Gets the enumeration constant for this value, if defined in the enumeration, or a default value.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T GetEnumValueOrDefault<T>(
	this <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> defaultValue = null
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function GetEnumValueOrDefault(Of T) ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	Optional defaultValue As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> = Nothing
) As T
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
static T GetEnumValueOrDefault(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ value, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ defaultValue = nullptr
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member GetEnumValueOrDefault : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ?defaultValue : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 
(* Defaults:
        let _defaultValue = defaultArg defaultValue null
*)
-> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Value to attempt to return from enumeration.</dd><dt>defaultValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Value to return if enumeration value is not found.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of enumeration.</dd></dl>

#### Return Value
Type: *T*<br />Enumeration value specified, if found, or a default value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*value* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*T* is not an enum. -or- The type of *value* is not of type *T*. -or- The type of *value* is not an underlying type of *T*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>*value* is not type <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a>, <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>, <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>, <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>, or <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a>, or <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr></table>

## Remarks
If a default value is not defined, first enumeration value will be used.

## See Also


#### Reference
<a href="T_GSF_EnumExtensions">EnumExtensions Class</a><br /><a href="Overload_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />