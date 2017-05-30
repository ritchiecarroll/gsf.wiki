# DataSubscriber.OnMetaDataReceived Method 
 

Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_MetaDataReceived">MetaDataReceived</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected void OnMetaDataReceived(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> metadata
)
```

**VB**<br />
``` VB
Protected Sub OnMetaDataReceived ( 
	metadata As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>
)
```

**C++**<br />
``` C++
protected:
void OnMetaDataReceived(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ metadata
)
```

**F#**<br />
``` F#
member OnMetaDataReceived : 
        metadata : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function OnMetaDataReceived(metadata);
```


#### Parameters
&nbsp;<dl><dt>metadata</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">System.Data.DataSet</a><br />Meta-data <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> instance to send to client subscription.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />