# FacileActionAdapterBase.RespectOutputDemands Property 
 

Gets or sets flag indicating if action adapter should respect auto-start requests based on output demands.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RespectOutputDemands { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property RespectOutputDemands As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RespectOutputDemands {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
abstract RespectOutputDemands : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
override RespectOutputDemands : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_RespectOutputDemands();
function set_RespectOutputDemands(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IActionAdapter_RespectOutputDemands">IActionAdapter.RespectOutputDemands</a><br />

## Remarks
Action adapters are in the curious position of being able to both consume and produce points, as such the user needs to be able to control how their adapter will behave concerning routing demands when the adapter is setup to connect on demand. In the case of respecting auto-start output demands, as an example, this would be `true` for an action adapter that calculated measurement, but `false` for an action adapter used to archive inputs.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_FacileActionAdapterBase">FacileActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />