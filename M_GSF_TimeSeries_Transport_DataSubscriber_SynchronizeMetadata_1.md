# DataSubscriber.SynchronizeMetadata Method (DataSet)
 

Spawn meta-data synchronization.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SynchronizeMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> metadata
)
```

**VB**<br />
``` VB
Public Sub SynchronizeMetadata ( 
	metadata As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>
)
```

**C++**<br />
``` C++
public:
void SynchronizeMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ metadata
)
```

**F#**<br />
``` F#
member SynchronizeMetadata : 
        metadata : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SynchronizeMetadata(metadata);
```


#### Parameters
&nbsp;<dl><dt>metadata</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">System.Data.DataSet</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> to use for synchronization.</dd></dl>

## Remarks
This method makes sure only one meta-data synchronization happens at a time.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_DataSubscriber_SynchronizeMetadata">SynchronizeMetadata Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />