# OutputAdapterBase.Flush Method 
 

Blocks the current thread, if the <a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase</a> is connected, until all items in <a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase</a> queue are processed, and then stops processing.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Flush()
```

**VB**<br />
``` VB
Public Overridable Sub Flush
```

**C++**<br />
``` C++
public:
virtual void Flush()
```

**F#**<br />
``` F#
abstract Flush : unit -> unit 
override Flush : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Flush();
```


## Remarks

It is possible for items to be added to the queue while the flush is executing. The flush will continue to process items as quickly as possible until the queue is empty. Unless the user stops queuing items to be processed, the flush call may never return (not a happy situation on shutdown).

The <a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase</a> does not clear queue prior to destruction. If the user fails to call this method before the class is destructed, there may be items that remain unprocessed in the queue.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />