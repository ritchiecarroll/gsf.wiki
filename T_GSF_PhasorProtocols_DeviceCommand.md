# DeviceCommand Enumeration
 

Phasor enabled device commands enumeration.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum DeviceCommand
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Enumeration DeviceCommand
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum class DeviceCommand
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type DeviceCommand
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.DeviceCommand = function();
GSF.PhasorProtocols.DeviceCommand.createEnum('GSF.PhasorProtocols.DeviceCommand', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.DeviceCommand.DisableRealTimeData">**DisableRealTimeData**</td><td>1</td><td>0001 Turn off transmission of data frames.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.DeviceCommand.EnableRealTimeData">**EnableRealTimeData**</td><td>2</td><td>0010 Turn on transmission of data frames.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.DeviceCommand.SendHeaderFrame">**SendHeaderFrame**</td><td>3</td><td>0011 Send header file.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.DeviceCommand.SendConfigurationFrame1">**SendConfigurationFrame1**</td><td>4</td><td>0100 Send configuration file 1.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.DeviceCommand.SendConfigurationFrame2">**SendConfigurationFrame2**</td><td>5</td><td>0101 Send configuration file 2.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.DeviceCommand.ReceiveExtendedFrame">**ReceiveExtendedFrame**</td><td>8</td><td>1000 Receive extended frame for IEEE C37.118 / receive reference phasor for IEEE 1344.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.DeviceCommand.ReservedBits">**ReservedBits**</td><td>65520</td><td>Reserved bits.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />