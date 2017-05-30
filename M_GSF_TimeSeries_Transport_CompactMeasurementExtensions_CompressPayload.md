# CompactMeasurementExtensions.CompressPayload Method 
 

Attempts to compress payload of <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a> values onto the *destination* stream.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CompressPayload(
	this <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a>> compactMeasurements,
	<a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream</a> destination,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> compressionStrength,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeTime,
	ref <a href="T_GSF_TimeSeries_Transport_DataPacketFlags">DataPacketFlags</a> flags
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function CompressPayload ( 
	compactMeasurements As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a>),
	destination As <a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream</a>,
	compressionStrength As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>,
	includeTime As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	ByRef flags As <a href="T_GSF_TimeSeries_Transport_DataPacketFlags">DataPacketFlags</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CompressPayload(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a>^>^ compactMeasurements, 
	<a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream</a>^ destination, 
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> compressionStrength, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeTime, 
	<a href="T_GSF_TimeSeries_Transport_DataPacketFlags">DataPacketFlags</a>% flags
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member CompressPayload : 
        compactMeasurements : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a>> * 
        destination : <a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream</a> * 
        compressionStrength : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> * 
        includeTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        flags : <a href="T_GSF_TimeSeries_Transport_DataPacketFlags">DataPacketFlags</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.CompactMeasurementExtensions.CompressPayload = function(compactMeasurements, destination, compressionStrength, includeTime, flags);
```


#### Parameters
&nbsp;<dl><dt>compactMeasurements</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a>)<br />Payload of <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a> values.</dd><dt>destination</dt><dd>Type: <a href="T_GSF_IO_BlockAllocatedMemoryStream">GSF.IO.BlockAllocatedMemoryStream</a><br />Memory based *destination* stream to hold compressed payload.</dd><dt>compressionStrength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />Compression strength to use.</dd><dt>includeTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if time should be included in the compressed payload.</dd><dt>flags</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_DataPacketFlags">GSF.TimeSeries.Transport.DataPacketFlags</a><br />Current <a href="T_GSF_TimeSeries_Transport_DataPacketFlags">DataPacketFlags</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if payload was compressed and encoded onto *destination* stream; otherwise `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks

Compressed payload will only be encoded onto *destination* stream if compressed size would be smaller than normal serialized size.

As an optimization this function uses a compression method that uses pointers to native structures, as such the endian order encoding of the compressed data will always be in the native-endian order of the operating system. This will be an important consideration when writing a endian order neutral payload decompressor. To help with this the actual endian order used during compression is marked in the data flags. However, measurements values are consistently encoded in big-endian order prior to buffer compression.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_CompactMeasurementExtensions">CompactMeasurementExtensions Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />