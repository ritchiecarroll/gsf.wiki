# TriggerReason Enumeration
 

Macrodyne trigger reason enumeration (from Status 2 byte, bits 0-2).

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum TriggerReason
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Enumeration TriggerReason
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum class TriggerReason
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type TriggerReason
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.TriggerReason = function();
GSF.PhasorProtocols.Macrodyne.TriggerReason.createEnum('GSF.PhasorProtocols.Macrodyne.TriggerReason', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.TriggerReason.DigitalChannelTrigger">**DigitalChannelTrigger**</td><td>7</td><td>111 DCHN - Digital channel.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.TriggerReason.LinearCombinationTrigger">**LinearCombinationTrigger**</td><td>6</td><td>110 LNCM - Linear combination.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.TriggerReason.DfDtTrigger">**DfDtTrigger**</td><td>5</td><td>101 DFDT - Change in frequency over time.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.TriggerReason.FrequencyTrigger">**FrequencyTrigger**</td><td>4</td><td>100 FREQ - Maximum allowed offset from 60 Hz.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.TriggerReason.AngleDifferenceTrigger">**AngleDifferenceTrigger**</td><td>3</td><td>011 ANGD - Angle difference from reference.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.TriggerReason.MaximumMagnitudeTrigger">**MaximumMagnitudeTrigger**</td><td>2</td><td>010 VMAX - Maximum magnitude.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.TriggerReason.MinimumMagnitudeTrigger">**MinimumMagnitudeTrigger**</td><td>1</td><td>001 VMIN - Minimum magnitude.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.TriggerReason.UserDefined">**UserDefined**</td><td>0</td><td>000 USER - Manual trigger.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />