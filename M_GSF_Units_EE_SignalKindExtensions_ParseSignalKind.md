# SignalKindExtensions.ParseSignalKind Method 
 

Gets the <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> for the specified *acronym*.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> ParseSignalKind(
	this <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> acronym
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ParseSignalKind ( 
	acronym As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Units_EE_SignalKind">SignalKind</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> ParseSignalKind(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ acronym
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ParseSignalKind : 
        acronym : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.EE.SignalKindExtensions.ParseSignalKind = function(acronym);
```


#### Parameters
&nbsp;<dl><dt>acronym</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Acronym of the desired <a href="T_GSF_Units_EE_SignalKind">SignalKind</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Units_EE_SignalKind">SignalKind</a><br />The <a href="T_GSF_Units_EE_SignalKind">SignalKind</a> for the specified *acronym*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Units_EE_SignalKindExtensions">SignalKindExtensions Class</a><br /><a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />