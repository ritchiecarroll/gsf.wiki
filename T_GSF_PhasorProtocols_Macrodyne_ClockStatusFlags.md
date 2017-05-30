# ClockStatusFlags Enumeration
 

Macrodyne clock status flags enumeration (from byte 1 in time string).

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum ClockStatusFlags
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration ClockStatusFlags
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class ClockStatusFlags
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type ClockStatusFlags
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.ClockStatusFlags = function();
GSF.PhasorProtocols.Macrodyne.ClockStatusFlags.createEnum('GSF.PhasorProtocols.Macrodyne.ClockStatusFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.ClockStatusFlags.DacBeyondLimits">**DacBeyondLimits**</td><td>1</td><td>Set when DAC811 adjustment on the GPS board is beyond limits.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.ClockStatusFlags.GpsComIssue">**GpsComIssue**</td><td>2</td><td>Set when the time output is that from the internal buffer (in GPS board processor) incremented by one second.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.ClockStatusFlags.GpsUnlocked">**GpsUnlocked**</td><td>4</td><td>Set when the internal oscillator is not disciplined (the GPS clock is not locked).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.ClockStatusFlags.GpsTimeInvalid">**GpsTimeInvalid**</td><td>8</td><td>Set when the last GPS receiver time tag was invalid.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.ClockStatusFlags.ResynchronizationPending">**ResynchronizationPending**</td><td>16</td><td>Set when the system is about to be resynchronized to the GPS receiver.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.ClockStatusFlags.ErrorCondition">**ErrorCondition**</td><td>32</td><td>Set when an error condition exists.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.ClockStatusFlags.UsingLocalTime">**UsingLocalTime**</td><td>64</td><td>Set for local time mode, cleared for UTC mode.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.ClockStatusFlags.ClockAndReceiverOutOfSync">**ClockAndReceiverOutOfSync**</td><td>128</td><td>Set when the GPS clock 1 PPS and the GPS receiver 1 PPS differ by more than 5 microseconds.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.ClockStatusFlags.NoFlags">**NoFlags**</td><td>0</td><td>No flags.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />