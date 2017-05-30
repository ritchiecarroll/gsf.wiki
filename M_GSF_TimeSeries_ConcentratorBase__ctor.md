# ConcentratorBase Constructor 
 

Creates a new <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected ConcentratorBase()
```

**VB**<br />
``` VB
Protected Sub New
```

**C++**<br />
``` C++
protected:
ConcentratorBase()
```

**F#**<br />
``` F#
new : unit -> ConcentratorBase
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.ConcentratorBase = function();
```


## Remarks
Concentration will not begin until consumer "Starts" concentrator (i.e., calling <a href="M_GSF_TimeSeries_ConcentratorBase_Start">Start()</a> method or setting `<a href="P_GSF_TimeSeries_ConcentratorBase_Enabled">Enabled</a> = true`).

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="Overload_GSF_TimeSeries_ConcentratorBase__ctor">ConcentratorBase Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />