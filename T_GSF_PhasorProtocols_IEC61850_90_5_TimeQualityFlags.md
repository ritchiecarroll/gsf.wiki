# TimeQualityFlags Enumeration
 

Time quality flags enumeration.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum TimeQualityFlags
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration TimeQualityFlags
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class TimeQualityFlags
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type TimeQualityFlags
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.TimeQualityFlags = function();
GSF.PhasorProtocols.IEC61850_90_5.TimeQualityFlags.createEnum('GSF.PhasorProtocols.IEC61850_90_5.TimeQualityFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityFlags.Reserved">**Reserved**</td><td>2147483648</td><td>Reserved bit.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityFlags.LeapSecondDirection">**LeapSecondDirection**</td><td>1073741824</td><td>Leap second direction – 0 for add, 1 for delete.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityFlags.LeapSecondOccurred">**LeapSecondOccurred**</td><td>536870912</td><td>Leap second occurred – set in the first second after the leap second occurs and remains set for 24 hours.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityFlags.LeapSecondPending">**LeapSecondPending**</td><td>268435456</td><td>Leap second pending – set before a leap second occurs and cleared in the second after the leap second occurs.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityFlags.TimeQualityIndicatorCodeMask">**TimeQualityIndicatorCodeMask**</td><td>251658240</td><td>Time quality indicator code mask.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityFlags.NoFlags">**NoFlags**</td><td>0</td><td>No flags.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />