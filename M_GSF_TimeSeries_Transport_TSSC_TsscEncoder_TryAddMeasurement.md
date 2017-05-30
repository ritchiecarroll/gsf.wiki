# TsscEncoder.TryAddMeasurement Method 
 

Adds the supplied measurement to the stream. If the stream is full, this method returns false.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport_TSSC">GSF.TimeSeries.Transport.TSSC</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryAddMeasurement(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> id,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> quality,
	<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> value
)
```

**VB**<br />
``` VB
Public Function TryAddMeasurement ( 
	id As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	timestamp As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	quality As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryAddMeasurement(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> id, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> quality, 
	<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> value
)
```

**F#**<br />
``` F#
member TryAddMeasurement : 
        id : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        timestamp : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        quality : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryAddMeasurement(id, timestamp, quality, value);
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />the id</dd><dt>timestamp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />the timestamp in ticks</dd><dt>quality</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />the quality</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />the value</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful, false otherwise.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_TSSC_TsscEncoder">TsscEncoder Class</a><br /><a href="N_GSF_TimeSeries_Transport_TSSC">GSF.TimeSeries.Transport.TSSC Namespace</a><br />