# GpsStatus Enumeration
 

Macrodyne GPS status enumeration (from Status 2 byte, bits 3-4).

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum GpsStatus
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Enumeration GpsStatus
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum class GpsStatus
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type GpsStatus
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.GpsStatus = function();
GSF.PhasorProtocols.Macrodyne.GpsStatus.createEnum('GSF.PhasorProtocols.Macrodyne.GpsStatus', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.GpsStatus.StatusIsGood">**StatusIsGood**</td><td>0</td><td>00 - GPS clock status is good.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.GpsStatus.NoStatus1">**NoStatus1**</td><td>8</td><td>01 - None (undefined state 1).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.GpsStatus.NoStatus2">**NoStatus2**</td><td>16</td><td>10 - None (undefined state 2).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.GpsStatus.StatusIsBad">**StatusIsBad**</td><td>24</td><td>11 - GPS clock status is bad.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />