# DataPacketFlags Enumeration<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a> data packet flags.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum DataPacketFlags
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration DataPacketFlags
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class DataPacketFlags
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type DataPacketFlags
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.DataPacketFlags = function();
GSF.TimeSeries.Transport.DataPacketFlags.createEnum('GSF.TimeSeries.Transport.DataPacketFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.DataPacketFlags.Synchronized">**Synchronized**</td><td>1</td><td>Determines if data packet is synchronized.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.DataPacketFlags.Compact">**Compact**</td><td>2</td><td>Determines if serialized measurement is compact.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.DataPacketFlags.CipherIndex">**CipherIndex**</td><td>4</td><td>Determines which cipher index to use when encrypting data packet.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.DataPacketFlags.Compressed">**Compressed**</td><td>8</td><td>Determines if data packet payload is compressed.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.DataPacketFlags.LittleEndianCompression">**LittleEndianCompression**</td><td>16</td><td>Determines if the compressed data payload is in little-endian order.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.DataPacketFlags.NoFlags">**NoFlags**</td><td>0</td><td>No flags set.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />