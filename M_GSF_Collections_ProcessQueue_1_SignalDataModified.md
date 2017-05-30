# ProcessQueue(*T*).SignalDataModified Method 
 

Manually signals that data has been modified and processing should resume.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void SignalDataModified()
```

**VB**<br />
``` VB
Public Overridable Sub SignalDataModified
```

**C++**<br />
``` C++
public:
virtual void SignalDataModified()
```

**F#**<br />
``` F#
abstract SignalDataModified : unit -> unit 
override SignalDataModified : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function SignalDataModified();
```


## Remarks
This function should be called in cases where a user may need to signal data modification. For example, if *T* was a dictionary or list that was updated - you would need to manually signal that data had changed in this item.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />