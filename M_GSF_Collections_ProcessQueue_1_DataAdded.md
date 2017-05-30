# ProcessQueue(*T*).DataAdded Method 
 

Notifies queue that data was added and/or modified, so it can begin processing data.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void DataAdded()
```

**VB**<br />
``` VB
Protected Overridable Sub DataAdded
```

**C++**<br />
``` C++
protected:
virtual void DataAdded()
```

**F#**<br />
``` F#
abstract DataAdded : unit -> unit 
override DataAdded : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function DataAdded();
```


## Remarks

Derived classes *must* make sure to call this method after data gets added, so that the process timer can be enabled for intervaled <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> and data processing can begin.

To make sure items in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> always get processed, this function is expected to be invoked from within a SyncLock of the exposed SyncRoot (i.e., InternalList).


## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />