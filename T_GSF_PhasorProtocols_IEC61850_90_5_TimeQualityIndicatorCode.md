# TimeQualityIndicatorCode Enumeration
 

Time quality indicator code enumeration.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum TimeQualityIndicatorCode
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Enumeration TimeQualityIndicatorCode
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public enum class TimeQualityIndicatorCode
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type TimeQualityIndicatorCode
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode = function();
GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.createEnum('GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.Failure">**Failure**</td><td>251658240</td><td>1111 - 0xF: Fault--clock failure, time not reliable.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.UnlockedWithin10Seconds">**UnlockedWithin10Seconds**</td><td>184549376</td><td>1011 - 0xB: Clock unlocked, time within 10^1 s.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.UnlockedWithin1Second">**UnlockedWithin1Second**</td><td>167772160</td><td>1010 - 0xA: Clock unlocked, time within 10^0 s.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.UnlockedWithinPoint1Seconds">**UnlockedWithinPoint1Seconds**</td><td>150994944</td><td>1001 - 0x9: Clock unlocked, time within 10^-1 s.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.UnlockedWithinPoint01Seconds">**UnlockedWithinPoint01Seconds**</td><td>134217728</td><td>1000 - 0x8: Clock unlocked, time within 10^-2 s.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.UnlockedWithinPoint001Seconds">**UnlockedWithinPoint001Seconds**</td><td>117440512</td><td>0111 - 0x7: Clock unlocked, time within 10^-3 s.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.UnlockedWithinPoint0001Seconds">**UnlockedWithinPoint0001Seconds**</td><td>100663296</td><td>0110 - 0x6: Clock unlocked, time within 10^-4 s.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.UnlockedWithinPoint00001Seconds">**UnlockedWithinPoint00001Seconds**</td><td>83886080</td><td>0101 - 0x5: Clock unlocked, time within 10^-5 s.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.UnlockedWithinPoint000001Seconds">**UnlockedWithinPoint000001Seconds**</td><td>67108864</td><td>0100 - 0x4: Clock unlocked, time within 10^-6 s.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.UnlockedWithinPoint0000001Seconds">**UnlockedWithinPoint0000001Seconds**</td><td>50331648</td><td>0011 - 0x3: Clock unlocked, time within 10^-7 s.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.UnlockedWithinPoint00000001Seconds">**UnlockedWithinPoint00000001Seconds**</td><td>33554432</td><td>0010 - 0x2: Clock unlocked, time within 10^-8 s.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.UnlockedWithinPoint000000001Seconds">**UnlockedWithinPoint000000001Seconds**</td><td>16777216</td><td>0001 - 0x1: Clock unlocked, time within 10^-9 s.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.IEC61850_90_5.TimeQualityIndicatorCode.Locked">**Locked**</td><td>0</td><td>0000 - 0x0: Normal operation, clock locked.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />