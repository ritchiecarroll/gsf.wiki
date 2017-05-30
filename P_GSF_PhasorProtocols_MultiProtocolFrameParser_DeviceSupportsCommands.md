# MultiProtocolFrameParser.DeviceSupportsCommands Property 
 

Gets or sets flag that determines if a device supports commands.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> DeviceSupportsCommands { get; set; }
```

**VB**<br />
``` VB
Public Property DeviceSupportsCommands As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> DeviceSupportsCommands {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member DeviceSupportsCommands : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DeviceSupportsCommands();
function set_DeviceSupportsCommands(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
This property is automatically derived based on the selected <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_PhasorProtocol">PhasorProtocol</a>, <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_TransportProtocol">TransportProtocol</a> and <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionString">ConnectionString</a>, but can be overridden if the consumer already knows that a device supports commands.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />