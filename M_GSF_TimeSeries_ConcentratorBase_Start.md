# ConcentratorBase.Start Method 
 

Starts the concentrator, if it is not already running.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Start()
```

**VB**<br />
``` VB
Public Overridable Sub Start
```

**C++**<br />
``` C++
public:
virtual void Start()
```

**F#**<br />
``` F#
abstract Start : unit -> unit 
override Start : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Start();
```


## Remarks
Concentrator must be started by calling Start() method or setting `<a href="P_GSF_TimeSeries_ConcentratorBase_Enabled">Enabled</a> = true`) before concentration will begin.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />