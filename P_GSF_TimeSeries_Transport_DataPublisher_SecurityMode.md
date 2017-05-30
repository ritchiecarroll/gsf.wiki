# DataPublisher.SecurityMode Property 
 

Gets or sets the security mode of the <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a>'s command channel.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="T_GSF_TimeSeries_Transport_SecurityMode">SecurityMode</a>.None)]
public <a href="T_GSF_TimeSeries_Transport_SecurityMode">SecurityMode</a> SecurityMode { get; set; }
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="T_GSF_TimeSeries_Transport_SecurityMode">SecurityMode</a>.None)>
Public Property SecurityMode As <a href="T_GSF_TimeSeries_Transport_SecurityMode">SecurityMode</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="T_GSF_TimeSeries_Transport_SecurityMode">SecurityMode</a>::None)]
property <a href="T_GSF_TimeSeries_Transport_SecurityMode">SecurityMode</a> SecurityMode {
	<a href="T_GSF_TimeSeries_Transport_SecurityMode">SecurityMode</a> get ();
	void set (<a href="T_GSF_TimeSeries_Transport_SecurityMode">SecurityMode</a> value);
}
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_ConnectionStringParameterAttribute">ConnectionStringParameterAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="T_GSF_TimeSeries_Transport_SecurityMode">SecurityMode</a>.None)>]
member SecurityMode : <a href="T_GSF_TimeSeries_Transport_SecurityMode">SecurityMode</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_SecurityMode();
function set_SecurityMode(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_Transport_SecurityMode">SecurityMode</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />