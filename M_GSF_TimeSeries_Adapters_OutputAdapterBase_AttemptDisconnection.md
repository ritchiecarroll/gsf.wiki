# OutputAdapterBase.AttemptDisconnection Method 
 

Attempts to disconnect from data output stream.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected abstract void AttemptDisconnection()
```

**VB**<br />
``` VB
Protected MustOverride Sub AttemptDisconnection
```

**C++**<br />
``` C++
protected:
virtual void AttemptDisconnection() abstract
```

**F#**<br />
``` F#
abstract AttemptDisconnection : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function AttemptDisconnection();
```


## Remarks
Derived classes should attempt disconnect from data output stream here. Any exceptions thrown by this implementation will be reported to host via <a href="E_GSF_TimeSeries_Adapters_AdapterBase_ProcessException">ProcessException</a> event.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />