# Common.GetFormattedProtocolName Method 
 

Returns display friendly protocol name.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetFormattedProtocolName(
	this <a href="T_GSF_PhasorProtocols_PhasorProtocol">PhasorProtocol</a> protocol
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function GetFormattedProtocolName ( 
	protocol As <a href="T_GSF_PhasorProtocols_PhasorProtocol">PhasorProtocol</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetFormattedProtocolName(
	<a href="T_GSF_PhasorProtocols_PhasorProtocol">PhasorProtocol</a> protocol
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member GetFormattedProtocolName : 
        protocol : <a href="T_GSF_PhasorProtocols_PhasorProtocol">PhasorProtocol</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Common.GetFormattedProtocolName = function(protocol);
```


#### Parameters
&nbsp;<dl><dt>protocol</dt><dd>Type: <a href="T_GSF_PhasorProtocols_PhasorProtocol">GSF.PhasorProtocols.PhasorProtocol</a><br /><a href="T_GSF_PhasorProtocols_PhasorProtocol">PhasorProtocol</a> to return display name for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Friendly protocol display name for specified phasor *protocol*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_PhasorProtocols_PhasorProtocol">PhasorProtocol</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Common">Common Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />