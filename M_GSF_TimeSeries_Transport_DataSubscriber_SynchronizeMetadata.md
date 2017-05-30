# DataSubscriber.SynchronizeMetadata Method 
 

Handles meta-data synchronization to local system.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void SynchronizeMetadata()
```

**VB**<br />
``` VB
Protected Overridable Sub SynchronizeMetadata
```

**C++**<br />
``` C++
protected:
virtual void SynchronizeMetadata()
```

**F#**<br />
``` F#
abstract SynchronizeMetadata : unit -> unit 
override SynchronizeMetadata : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function SynchronizeMetadata();
```


## Remarks
This function should only be initiated from call to <a href="M_GSF_TimeSeries_Transport_DataSubscriber_SynchronizeMetadata_1">SynchronizeMetadata(DataSet)</a> to make sure only one meta-data synchronization happens at once. Users can override this method to customize process of meta-data synchronization.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_DataSubscriber_SynchronizeMetadata">SynchronizeMetadata Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />