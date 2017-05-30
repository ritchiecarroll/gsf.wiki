# MultiProtocolFrameParser.SendDeviceCommand Method 
 

Sends the specified <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> to the remote device.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> SendDeviceCommand(
	<a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> command
)
```

**VB**<br />
``` VB
Public Function SendDeviceCommand ( 
	command As <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>^ SendDeviceCommand(
	<a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> command
)
```

**F#**<br />
``` F#
member SendDeviceCommand : 
        command : <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> 

```

**JavaScript**<br />
``` JavaScript
function SendDeviceCommand(command);
```


#### Parameters
&nbsp;<dl><dt>command</dt><dd>Type: <a href="T_GSF_PhasorProtocols_DeviceCommand">GSF.PhasorProtocols.DeviceCommand</a><br /><a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> to send to the remote device.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>.

## Remarks
Command will only be sent if <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_DeviceSupportsCommands">DeviceSupportsCommands</a> is `true` and <a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />