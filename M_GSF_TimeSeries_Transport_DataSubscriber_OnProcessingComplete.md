# DataSubscriber.OnProcessingComplete Method (String)
 

Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_ProcessingComplete">ProcessingComplete</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected void OnProcessingComplete(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> source
)
```

**VB**<br />
``` VB
Protected Sub OnProcessingComplete ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
void OnProcessingComplete(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ source
)
```

**F#**<br />
``` F#
member OnProcessingComplete : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function OnProcessingComplete(source);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Type name of adapter that sent the processing completed notification.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_DataSubscriber_OnProcessingComplete">OnProcessingComplete Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />