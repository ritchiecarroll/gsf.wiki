# StatusFlags Enumeration
 

Status flags enumeration.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum StatusFlags
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration StatusFlags
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class StatusFlags
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type StatusFlags
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.StatusFlags = function();
GSF.PhasorProtocols.IEC61850_90_5.StatusFlags.createEnum('GSF.PhasorProtocols.IEC61850_90_5.StatusFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.StatusFlags.DataIsValid">**DataIsValid**</td><td>32768</td><td>Data is valid (0 when device data is valid, 1 when invalid or device is in test mode).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.StatusFlags.DeviceError">**DeviceError**</td><td>16384</td><td>Device error including configuration error, 0 when no error.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.StatusFlags.DeviceSynchronizationError">**DeviceSynchronizationError**</td><td>8192</td><td>Device synchronization error, 0 when in sync.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.StatusFlags.DataSortingType">**DataSortingType**</td><td>4096</td><td>Data sorting type, 0 by timestamp, 1 by arrival.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.StatusFlags.DeviceTriggerDetected">**DeviceTriggerDetected**</td><td>2048</td><td>Device trigger detected, 0 when no trigger.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.StatusFlags.ConfigurationChanged">**ConfigurationChanged**</td><td>1024</td><td>Configuration changed, set to 1 for one minute when configuration changed.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.StatusFlags.ReservedFlags">**ReservedFlags**</td><td>960</td><td>Reserved bits for security, presently set to 0.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.StatusFlags.UnlockedTimeMask">**UnlockedTimeMask**</td><td>48</td><td>Unlocked time mask.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.StatusFlags.TriggerReasonMask">**TriggerReasonMask**</td><td>15</td><td>Trigger reason mask.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.StatusFlags.NoFlags">**NoFlags**</td><td>0</td><td>No flags.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />