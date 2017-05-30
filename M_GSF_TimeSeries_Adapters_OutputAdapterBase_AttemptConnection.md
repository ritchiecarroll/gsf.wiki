# OutputAdapterBase.AttemptConnection Method 
 

Attempts to connect to data output stream.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected abstract void AttemptConnection()
```

**VB**<br />
``` VB
Protected MustOverride Sub AttemptConnection
```

**C++**<br />
``` C++
protected:
virtual void AttemptConnection() abstract
```

**F#**<br />
``` F#
abstract AttemptConnection : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function AttemptConnection();
```


## Remarks
Derived classes should attempt connection to data output stream here. Any exceptions thrown by this implementation will result in restart of the connection cycle.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />