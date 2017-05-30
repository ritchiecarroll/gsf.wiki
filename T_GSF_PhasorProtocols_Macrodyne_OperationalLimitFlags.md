# OperationalLimitFlags Enumeration
 

Macrodyne operational limit reached flags enumeration (from <a href="T_GSF_PhasorProtocols_Macrodyne_DeviceCommand">RequestOperationalLimitFlags</a> first byte of 3 byte response).

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum OperationalLimitFlags
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration OperationalLimitFlags
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class OperationalLimitFlags
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type OperationalLimitFlags
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags = function();
GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags.createEnum('GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags.VMinLimitReached">**VMinLimitReached**</td><td>1</td><td>VMIN operations limit reached.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags.VMaxLimitReached">**VMaxLimitReached**</td><td>2</td><td>VMAX operations limit reached.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags.AngdLimitReached">**AngdLimitReached**</td><td>4</td><td>ANGD operations limit reached.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags.FreqLimitReached">**FreqLimitReached**</td><td>8</td><td>FREQ operations limit reached.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags.DtDtLimitReached">**DtDtLimitReached**</td><td>16</td><td>DFDT operations limit reached.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags.LncmLimitReached">**LncmLimitReached**</td><td>32</td><td>LNCM operations limit reached.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags.NotUsed1">**NotUsed1**</td><td>64</td><td>Bit not used (undefined bit 1).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags.NotUsed2">**NotUsed2**</td><td>128</td><td>Bit not used (undefined bit 2).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OperationalLimitFlags.NoFlags">**NoFlags**</td><td>0</td><td>No flags.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />