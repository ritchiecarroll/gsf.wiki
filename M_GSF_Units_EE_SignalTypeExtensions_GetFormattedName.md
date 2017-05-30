# SignalTypeExtensions.GetFormattedName Method 
 

Returns display friendly signal type name.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetFormattedName(
	this <a href="T_GSF_Units_EE_SignalType">SignalType</a> signalType
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function GetFormattedName ( 
	signalType As <a href="T_GSF_Units_EE_SignalType">SignalType</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetFormattedName(
	<a href="T_GSF_Units_EE_SignalType">SignalType</a> signalType
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member GetFormattedName : 
        signalType : <a href="T_GSF_Units_EE_SignalType">SignalType</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.EE.SignalTypeExtensions.GetFormattedName = function(signalType);
```


#### Parameters
&nbsp;<dl><dt>signalType</dt><dd>Type: <a href="T_GSF_Units_EE_SignalType">GSF.Units.EE.SignalType</a><br /><a href="T_GSF_Units_EE_SignalType">SignalType</a> to return display name for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Friendly protocol display name for specified *signalType*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_Units_EE_SignalType">SignalType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Units_EE_SignalTypeExtensions">SignalTypeExtensions Class</a><br /><a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />