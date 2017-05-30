# MemberInfoExtensions.TryGetAttribute(*TMemberInfo*) Method (*TMemberInfo*, String, Attribute)
 

Attempts to get the specified *attribute* from a <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> object, returning `true` if it does.

**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetAttribute<TMemberInfo>(
	this TMemberInfo member,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> attributeName,
	out <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> attribute
)
where TMemberInfo : <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function TryGetAttribute(Of TMemberInfo As <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>) ( 
	member As TMemberInfo,
	attributeName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef attribute As <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TMemberInfo>
where TMemberInfo : <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetAttribute(
	TMemberInfo member, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ attributeName, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>^% attribute
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member TryGetAttribute : 
        member : 'TMemberInfo * 
        attributeName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        attribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>  when 'TMemberInfo : <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>member</dt><dd>Type: *TMemberInfo*<br />The <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> object over which to search attributes.</dd><dt>attributeName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the type of the <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> to look for.</dd><dt>attribute</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">System.Attribute</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> that was found, if any.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TMemberInfo</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> or derived type to get <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> from.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *attribute* was found; otherwise `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
If more than of the same type of attribute exists on the member, only the first one is returned.

## See Also


#### Reference
<a href="T_GSF_Reflection_MemberInfoExtensions">MemberInfoExtensions Class</a><br /><a href="Overload_GSF_Reflection_MemberInfoExtensions_TryGetAttribute">TryGetAttribute Overload</a><br /><a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />