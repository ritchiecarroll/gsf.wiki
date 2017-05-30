# MemberInfoExtensions.TryGetAttributes(*TMemberInfo*, *TAttribute*) Method (*TMemberInfo*, *TAttribute*[])
 

Attempts to get the specified *attributes* from a <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> object, returning `true` if it does.

**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetAttributes<TMemberInfo, TAttribute>(
	this TMemberInfo member,
	out TAttribute[] attributes
)
where TMemberInfo : <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>
where TAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function TryGetAttributes(Of TMemberInfo As <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>, TAttribute As <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>) ( 
	member As TMemberInfo,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef attributes As TAttribute()
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TMemberInfo, typename TAttribute>
where TMemberInfo : <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>
where TAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetAttributes(
	TMemberInfo member, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] array<TAttribute>^% attributes
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member TryGetAttributes : 
        member : 'TMemberInfo * 
        attributes : 'TAttribute[] byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>  when 'TMemberInfo : <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> when 'TAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>member</dt><dd>Type: *TMemberInfo*<br />The <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> object over which to search attributes.</dd><dt>attributes</dt><dd>Type: *TAttribute*[]<br />The array of <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> objects that were found, if any.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TMemberInfo</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> or derived type to get <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> from.</dd><dt>TAttribute</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> to attempt to retrieve.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *attributes* was found; otherwise `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Reflection_MemberInfoExtensions">MemberInfoExtensions Class</a><br /><a href="Overload_GSF_Reflection_MemberInfoExtensions_TryGetAttributes">TryGetAttributes Overload</a><br /><a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />