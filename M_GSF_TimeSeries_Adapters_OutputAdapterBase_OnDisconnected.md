# OutputAdapterBase.OnDisconnected Method 
 

Called when data input source is disconnected.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnDisconnected()
```

**VB**<br />
``` VB
Protected Overridable Sub OnDisconnected
```

**C++**<br />
``` C++
protected:
virtual void OnDisconnected()
```

**F#**<br />
``` F#
abstract OnDisconnected : unit -> unit 
override OnDisconnected : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnDisconnected();
```


## Remarks
Derived classes should call this method manually if <a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_UseAsyncConnect">UseAsyncConnect</a> is `true`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />