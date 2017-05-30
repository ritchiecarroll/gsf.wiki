# OnlineDataFormatFlags Enumeration
 

Macrodyne ON-LINE data format flags enumeration (from <a href="T_GSF_PhasorProtocols_Macrodyne_DeviceCommand">RequestOnlineDataFormat</a> 2 byte response).

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum OnlineDataFormatFlags
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration OnlineDataFormatFlags
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class OnlineDataFormatFlags
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type OnlineDataFormatFlags
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags = function();
GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.createEnum('GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Status2ByteEnabled">**Status2ByteEnabled**</td><td>1</td><td>Status 2 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.TimestampEnabled">**TimestampEnabled**</td><td>2</td><td>Timestamp enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Phasor2Enabled">**Phasor2Enabled**</td><td>4</td><td>Phasor 2 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Phasor3Enabled">**Phasor3Enabled**</td><td>8</td><td>Phasor 3 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Phasor4Enabled">**Phasor4Enabled**</td><td>16</td><td>Phasor 4 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Phasor5Enabled">**Phasor5Enabled**</td><td>32</td><td>Phasor 5 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.ReferenceEnabled">**ReferenceEnabled**</td><td>64</td><td>Reference enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Digital1Enabled">**Digital1Enabled**</td><td>128</td><td>Digital channel 1 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Phasor6Enabled">**Phasor6Enabled**</td><td>256</td><td>Phasor 6 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Phasor7Enabled">**Phasor7Enabled**</td><td>512</td><td>Phasor 7 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Phasor8Enabled">**Phasor8Enabled**</td><td>1024</td><td>Phasor 8 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Phasor9Enabled">**Phasor9Enabled**</td><td>2048</td><td>Phasor 9 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Phasor10Enabled">**Phasor10Enabled**</td><td>4096</td><td>Phasor 10 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.Digital2Enabled">**Digital2Enabled**</td><td>8192</td><td>Digital channel 2 enabled.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.NotUsed1">**NotUsed1**</td><td>16384</td><td>Bit not used (undefined bit 1).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.NotUsed2">**NotUsed2**</td><td>32768</td><td>Bit not used (undefined bit 2).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags.NoFlags">**NoFlags**</td><td>0</td><td>No flags.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />