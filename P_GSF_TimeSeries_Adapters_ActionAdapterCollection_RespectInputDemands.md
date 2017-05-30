# ActionAdapterCollection.RespectInputDemands Property 
 

Gets or sets flag indicating if action adapter should respect auto-start requests based on input demands.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RespectInputDemands { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property RespectInputDemands As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RespectInputDemands {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
abstract RespectInputDemands : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
override RespectInputDemands : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_RespectInputDemands();
function set_RespectInputDemands(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IActionAdapter_RespectInputDemands">IActionAdapter.RespectInputDemands</a><br />

## Remarks
Action adapters are in the curious position of being able to both consume and produce points, as such the user needs to be able to control how their adapter will behave concerning routing demands when the adapter is setup to connect on demand. In the case of respecting auto-start input demands, as an example, this would be `false` for an action adapter that calculated measurement, but `true` for an action adapter used to archive inputs.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />