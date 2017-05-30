# TsscDecoder.TryGetMeasurement Method 
 

Reads the next measurement from the stream. If the end of the stream has been encountered, return false.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport_TSSC">GSF.TimeSeries.Transport.TSSC</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetMeasurement(
	out <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> id,
	out <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> timestamp,
	out <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> quality,
	out <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> value
)
```

**VB**<br />
``` VB
Public Function TryGetMeasurement ( 
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef id As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef timestamp As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef quality As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef value As <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetMeasurement(
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a>% id, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>% timestamp, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a>% quality, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a>% value
)
```

**F#**<br />
``` F#
member TryGetMeasurement : 
        id : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> byref * 
        timestamp : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> byref * 
        quality : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> byref * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float32</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryGetMeasurement(id, timestamp, quality, value);
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />the id</dd><dt>timestamp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />the timestamp in ticks</dd><dt>quality</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />the quality</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />the value</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful, false otherwise.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_TSSC_TsscDecoder">TsscDecoder Class</a><br /><a href="N_GSF_TimeSeries_Transport_TSSC">GSF.TimeSeries.Transport.TSSC Namespace</a><br />