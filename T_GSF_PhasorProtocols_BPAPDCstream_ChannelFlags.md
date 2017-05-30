# ChannelFlags Enumeration
 

Channel flags enumeration.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum ChannelFlags
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration ChannelFlags
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class ChannelFlags
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type ChannelFlags
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.ChannelFlags = function();
GSF.PhasorProtocols.BPAPDCstream.ChannelFlags.createEnum('GSF.PhasorProtocols.BPAPDCstream.ChannelFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.BPAPDCstream.ChannelFlags.DataIsValid">**DataIsValid**</td><td>128</td><td>Valid if not set (yes = 0).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.BPAPDCstream.ChannelFlags.TransmissionErrors">**TransmissionErrors**</td><td>64</td><td>Errors if set (yes = 1).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.BPAPDCstream.ChannelFlags.PmuSynchronized">**PmuSynchronized**</td><td>32</td><td>Not sync'd if set (yes = 0).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.BPAPDCstream.ChannelFlags.DataSortedByArrival">**DataSortedByArrival**</td><td>16</td><td>Data out of sync if set (yes = 1).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.BPAPDCstream.ChannelFlags.DataSortedByTimestamp">**DataSortedByTimestamp**</td><td>8</td><td>Sorted by timestamp if not set (yes = 0).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.BPAPDCstream.ChannelFlags.PdcExchangeFormat">**PdcExchangeFormat**</td><td>4</td><td>PDC format if set (yes = 1).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.BPAPDCstream.ChannelFlags.MacrodyneFormat">**MacrodyneFormat**</td><td>2</td><td>Macrodyne or IEEE format (Macrodyne = 1).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.BPAPDCstream.ChannelFlags.TimestampIncluded">**TimestampIncluded**</td><td>1</td><td>Timestamp included if not set (yes = 0).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.BPAPDCstream.ChannelFlags.NoFlags">**NoFlags**</td><td>0</td><td>No flags.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />