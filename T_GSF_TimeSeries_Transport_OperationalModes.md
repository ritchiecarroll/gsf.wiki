# OperationalModes Enumeration
 

Operational modes that affect how <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a> and <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a> communicate.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum OperationalModes
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration OperationalModes
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class OperationalModes
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type OperationalModes
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.OperationalModes = function();
GSF.TimeSeries.Transport.OperationalModes.createEnum('GSF.TimeSeries.Transport.OperationalModes', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.OperationalModes.VersionMask">**VersionMask**</td><td>31</td><td>Mask to get version number of protocol.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.OperationalModes.CompressionModeMask">**CompressionModeMask**</td><td>224</td><td>Mask to get mode of compression.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.OperationalModes.EncodingMask">**EncodingMask**</td><td>768</td><td>Mask to get character encoding used when exchanging messages between publisher and subscriber.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.OperationalModes.UseCommonSerializationFormat">**UseCommonSerializationFormat**</td><td>16777216</td><td>Determines type of serialization to use when exchanging signal index cache and metadata.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.OperationalModes.ReceiveExternalMetadata">**ReceiveExternalMetadata**</td><td>33554432</td><td>Determines whether external measurements are exchanged during metadata synchronization.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.OperationalModes.ReceiveInternalMetadata">**ReceiveInternalMetadata**</td><td>67108864</td><td>Determines whether internal measurements are exchanged during metadata synchronization.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.OperationalModes.CompressPayloadData">**CompressPayloadData**</td><td>536870912</td><td>Determines whether payload data is compressed when exchanging between publisher and subscriber.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.OperationalModes.CompressSignalIndexCache">**CompressSignalIndexCache**</td><td>1073741824</td><td>Determines whether the signal index cache is compressed when exchanging between publisher and subscriber.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.OperationalModes.CompressMetadata">**CompressMetadata**</td><td>2147483648</td><td>Determines whether metadata is compressed when exchanging between publisher and subscriber.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.OperationalModes.NoFlags">**NoFlags**</td><td>0</td><td>No flags set.</td></tr></table>

## Remarks
Operational modes are sent from a subscriber to a publisher to request operational behaviors for the connection, as a result the operation modes must be sent before any other command. The publisher may silently refuse some requests (e.g., compression) based on its configuration. Operational modes only apply to fundamental protocol control.

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />