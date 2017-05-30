# MultiProtocolFrameParser.SendRawDeviceCommand Method 
 

Sends the specified raw command to the remote device.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> SendRawDeviceCommand(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> rawCommand
)
```

**VB**<br />
``` VB
Public Function SendRawDeviceCommand ( 
	rawCommand As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>^ SendRawDeviceCommand(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> rawCommand
)
```

**F#**<br />
``` F#
member SendRawDeviceCommand : 
        rawCommand : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> 

```

**JavaScript**<br />
``` JavaScript
function SendRawDeviceCommand(rawCommand);
```


#### Parameters
&nbsp;<dl><dt>rawCommand</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br /><a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a> to send to the remote device.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>.

## Remarks
Command will only be sent if <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_DeviceSupportsCommands">DeviceSupportsCommands</a> is `true` and <a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />