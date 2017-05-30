# IAdapter.ConnectionInfo Property 
 

Gets connection info for adapter, if any.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ConnectionInfo { get; }
```

**VB**<br />
``` VB
ReadOnly Property ConnectionInfo As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
```

**C++**<br />
``` C++
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ConnectionInfo {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
}
```

**F#**<br />
``` F#
abstract ConnectionInfo : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_ConnectionInfo();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
For example, this could return IP or host name of source connection.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter Interface</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />