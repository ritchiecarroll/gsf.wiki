# ActionAdapterCollection.OnUnpublishedSamples Method 
 

Raises the <a href="E_GSF_TimeSeries_Adapters_ActionAdapterCollection_UnpublishedSamples">UnpublishedSamples</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnUnpublishedSamples(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> unpublishedSamples
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnUnpublishedSamples ( 
	unpublishedSamples As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnUnpublishedSamples(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> unpublishedSamples
)
```

**F#**<br />
``` F#
abstract OnUnpublishedSamples : 
        unpublishedSamples : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override OnUnpublishedSamples : 
        unpublishedSamples : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnUnpublishedSamples(unpublishedSamples);
```


#### Parameters
&nbsp;<dl><dt>unpublishedSamples</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total number of unpublished seconds of data in the queue.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />