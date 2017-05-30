# CompactMeasurementExtensions.DecompressPayload Method 
 

Decompresses <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a> values from the given *source* buffer.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a>[] DecompressPayload(
	this <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] source,
	<a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a> signalIndexCache,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dataLength,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> measurementCount,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeTime,
	<a href="T_GSF_TimeSeries_Transport_DataPacketFlags">DataPacketFlags</a> flags
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function DecompressPayload ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	signalIndexCache As <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a>,
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	dataLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	measurementCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	includeTime As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	flags As <a href="T_GSF_TimeSeries_Transport_DataPacketFlags">DataPacketFlags</a>
) As <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a>()
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static array<<a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a>^>^ DecompressPayload(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ source, 
	<a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a>^ signalIndexCache, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dataLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> measurementCount, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeTime, 
	<a href="T_GSF_TimeSeries_Transport_DataPacketFlags">DataPacketFlags</a> flags
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member DecompressPayload : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        signalIndexCache : <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a> * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        dataLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        measurementCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        includeTime : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        flags : <a href="T_GSF_TimeSeries_Transport_DataPacketFlags">DataPacketFlags</a> -> <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.CompactMeasurementExtensions.DecompressPayload = function(source, signalIndexCache, index, dataLength, measurementCount, includeTime, flags);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer with compressed <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a> payload.</dd><dt>signalIndexCache</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">GSF.TimeSeries.Transport.SignalIndexCache</a><br />Current <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a>.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index into buffer where compressed payload begins.</dd><dt>dataLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Length of all data within *source* buffer.</dd><dt>measurementCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of compressed measurements in the payload.</dd><dt>includeTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if timestamps as included in the payload.</dd><dt>flags</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_DataPacketFlags">GSF.TimeSeries.Transport.DataPacketFlags</a><br />Current <a href="T_GSF_TimeSeries_Transport_DataPacketFlags">DataPacketFlags</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a>[]<br />Decompressed <a href="T_GSF_TimeSeries_Transport_CompactMeasurement">CompactMeasurement</a> values from the given *source* buffer.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_CompactMeasurementExtensions">CompactMeasurementExtensions Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />