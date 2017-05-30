# StatusFlags Enumeration
 

Macrodyne status flags enumeration (from Status 1 byte).

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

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
GSF.PhasorProtocols.Macrodyne.StatusFlags = function();
GSF.PhasorProtocols.Macrodyne.StatusFlags.createEnum('GSF.PhasorProtocols.Macrodyne.StatusFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.StatusFlags.TriggerDetected">**TriggerDetected**</td><td>1</td><td>TRG = 1 - Trigger detected, table being collected.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.StatusFlags.OperationalLimitReached">**OperationalLimitReached**</td><td>2</td><td>OP = 1 - Operational limit reached.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.StatusFlags.ResetOccurred">**ResetOccurred**</td><td>4</td><td>UR = 1 - Reset occurred.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.StatusFlags.TimeError">**TimeError**</td><td>8</td><td>TTE = 1 - Error in GPS time or time tag.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.StatusFlags.ReferenceLost">**ReferenceLost**</td><td>16</td><td>RL = 1 - Reference expected but not received.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.StatusFlags.InputReferenceEnabled">**InputReferenceEnabled**</td><td>32</td><td>RI = 1 - Unit enabled to receive reference.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.StatusFlags.OuputReferenceEnabled">**OuputReferenceEnabled**</td><td>64</td><td>RO = 1 - Unit set to output reference.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.StatusFlags.TriggerDetectedMemoryFull">**TriggerDetectedMemoryFull**</td><td>128</td><td>Trigger detected, but memory full.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.StatusFlags.NoFlags">**NoFlags**</td><td>0</td><td>No flags.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />