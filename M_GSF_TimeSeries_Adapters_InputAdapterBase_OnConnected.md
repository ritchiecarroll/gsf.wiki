# InputAdapterBase.OnConnected Method 
 

Called when data input source connection is established.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnConnected()
```

**VB**<br />
``` VB
Protected Overridable Sub OnConnected
```

**C++**<br />
``` C++
protected:
virtual void OnConnected()
```

**F#**<br />
``` F#
abstract OnConnected : unit -> unit 
override OnConnected : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnConnected();
```


## Remarks
Derived classes should call this method manually if <a href="P_GSF_TimeSeries_Adapters_InputAdapterBase_UseAsyncConnect">UseAsyncConnect</a> is `true`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />