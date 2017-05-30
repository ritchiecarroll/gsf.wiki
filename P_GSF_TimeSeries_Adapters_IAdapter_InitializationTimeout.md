# IAdapter.InitializationTimeout Property 
 

Gets or sets maximum time system will wait during <a href="M_GSF_TimeSeries_Adapters_IAdapter_Start">Start()</a> for initialization.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> InitializationTimeout { get; set; }
```

**VB**<br />
``` VB
Property InitializationTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> InitializationTimeout {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
abstract InitializationTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_InitializationTimeout();
function set_InitializationTimeout(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
Implementers should use value <a href="http://msdn2.microsoft.com/en-us/library/65fh19xy" target="_blank">Infinite</a> to wait indefinitely.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter Interface</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />