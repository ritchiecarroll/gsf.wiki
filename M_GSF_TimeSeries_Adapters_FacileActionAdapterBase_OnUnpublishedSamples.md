# FacileActionAdapterBase.OnUnpublishedSamples Method 
 

Raises the <a href="E_GSF_TimeSeries_Adapters_FacileActionAdapterBase_UnpublishedSamples">UnpublishedSamples</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnUnpublishedSamples(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> seconds
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnUnpublishedSamples ( 
	seconds As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnUnpublishedSamples(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> seconds
)
```

**F#**<br />
``` F#
abstract OnUnpublishedSamples : 
        seconds : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override OnUnpublishedSamples : 
        seconds : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnUnpublishedSamples(seconds);
```


#### Parameters
&nbsp;<dl><dt>seconds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total number of unpublished seconds of data.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_FacileActionAdapterBase">FacileActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />