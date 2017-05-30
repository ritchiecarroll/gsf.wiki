# SignalIndexCache Constructor (DataSet, SignalIndexCache)
 

Creates a new local system cache from one that was received remotely.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SignalIndexCache(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> dataSource,
	<a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a> remoteCache
)
```

**VB**<br />
``` VB
Public Sub New ( 
	dataSource As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>,
	remoteCache As <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a>
)
```

**C++**<br />
``` C++
public:
SignalIndexCache(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ dataSource, 
	<a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a>^ remoteCache
)
```

**F#**<br />
``` F#
new : 
        dataSource : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> * 
        remoteCache : <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a> -> SignalIndexCache
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.SignalIndexCache = function(dataSource, remoteCache);
```


#### Parameters
&nbsp;<dl><dt>dataSource</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">System.Data.DataSet</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> based data source used to interpret local measurement keys.</dd><dt>remoteCache</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">GSF.TimeSeries.Transport.SignalIndexCache</a><br />Deserialized remote signal index cache.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_SignalIndexCache__ctor">SignalIndexCache Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />